# Matriz de Decisión

| Módulo | Carga CPU | Frecuencia de Cambio | Acoplamiento | Decisión |
|---|---|---|---|---|
| Autenticación / Usuarios | Baja | Baja | Alto (base de todo) | Mantener en Django |
| Catálogo de Tracks | Media | Baja | Alto (relacionado con Producer, Beat, Sample) | Mantener en Django |
| Charts / Rankings | Media | Media | Medio (consulta Track y Payment) | Mantener en Django |
| **Licensing** | **Media/Alta** | **Alta** | **Bajo (solo IDs de Track y User)** | **Estrangular** |

---

## Justificación del Módulo Elegido: Licensing

**Frecuencia de Cambio Alta.**
Los tipos de licencia (basic, premium, exclusive), sus precios y las reglas de negocio asociadas cambian con frecuencia sin necesidad de tocar el catálogo de tracks. Aislar esta lógica permite iterar rápido sin riesgo de romper otras partes del sistema.

**Consumo de Recursos Medio/Alto.**
Crear o validar una licencia implica múltiples pasos: validaciones de negocio, escritura en base de datos y potenciales notificaciones. Este flujo puede bloquear el hilo principal de Django y generar timeouts para otros usuarios concurrentes.

**Acoplamiento Bajo.**
El módulo de Licensing solo necesita el `track_id` y el `user_id` para operar. No comparte lógica interna con el catálogo ni con la autenticación, lo que hace trivial la comunicación vía API REST sin necesidad de compartir base de datos.

---

# Microservicio Flask

## Código + Breve Explicación

> El código completo está en `./flask_licensing/app.py`. Aquí se muestran los fragmentos más relevantes.

```python
LICENSE_PRICES = {
    "basic": 9.99,
    "premium": 29.99,
    "exclusive": 99.99,
}

@app.route("/api/v2/licensing/", methods=["POST"])
def crear_licencia():
    data = request.get_json()
    license_type = data.get("license_type")
    track_id = data.get("track_id")
    user_id = data.get("user_id")

    if not all([license_type, track_id, user_id]):
        return jsonify({"error": "Faltan campos: license_type, track_id, user_id"}), 400

    if license_type not in LICENSE_PRICES:
        return jsonify({"error": f"Tipo de licencia inválido: {license_type}"}), 400

    precio = LICENSE_PRICES[license_type]
    return jsonify({
        "mensaje": "Licencia creada correctamente",
        "license_type": license_type,
        "track_id": track_id,
        "user_id": user_id,
        "precio": precio,
    }), 201
```

El diccionario `LICENSE_PRICES` centraliza los precios por tipo — modificar reglas de negocio aquí no toca ninguna otra parte del sistema. El endpoint valida que los tres campos obligatorios (`license_type`, `track_id`, `user_id`) estén presentes y que el tipo de licencia sea válido, retornando errores `400` estructurados en JSON en caso contrario.

---

## Pruebas del Funcionamiento

Algunos casos de prueba usando PostMan

### Creación exitosa de licencia

![Prueba creación exitosa](https://github.com/miguelangel17z/tracks4u/blob/9b0701791907065fa0c6ca57f970c83112f44dc4/MediaWiki/Creacion%20Correcta%20de%20Licensia%20API%20V2.jpeg)

### Error — tipo de licencia inválido

![Prueba licencia inválida](https://github.com/miguelangel17z/tracks4u/blob/9b0701791907065fa0c6ca57f970c83112f44dc4/MediaWiki/Tipo%20de%20Licencia%20Invalida%20API%20V2.jpeg)
Tipo 

---



# Infraestructura y Ruteo

## docker-compose.yml

```yaml
version: "3.9"
services:
  django_web:
    build: .
    volumes:
      - .:/app
    expose:
      - "8000"
  flask_licensing:
    build: ./flask_licensing
    volumes:
      - ./flask_licensing:/app
    expose:
      - "5000"
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - django_web
      - flask_licensing
```

Se definen tres servicios que conviven en la misma red Docker. `django_web` levanta el monolito existente exponiéndolo internamente en el puerto 8000. `flask_licensing` levanta el microservicio estrangulado en el puerto 5000, construido desde su propio `Dockerfile` en `./flask_licensing`. Ninguno de los dos es accesible directamente desde el exterior, solo `nginx` abre el puerto 80 al mundo y actúa como único punto de entrada, dependiendo de que ambos servicios estén activos antes de arrancar.

---

## nginx.conf

```nginx
server {
    listen 80;

    # Todo lo demás va a Django
    location / {
        proxy_pass http://django_web:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # El módulo estrangulado va a Flask
    location /api/v2/licensing/ {
        proxy_pass http://flask_licensing:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Nginx bifurca el tráfico con una regla simple de prefijo. Cualquier petición que llegue a `/api/v2/licensing/` es redirigida al microservicio Flask — ahí vive ahora toda la lógica de licencias. El resto de rutas, incluyendo todas las de `/api/v1/`, caen en el bloque `location /` y siguen llegando al monolito Django sin ningún cambio. Los headers `Host` y `X-Real-IP` se propagan para que cada servicio pueda identificar el origen real de la petición.

## Diagrama de la Nueva Arquitectura 

![Nueva Arquitectura](https://github.com/miguelangel17z/tracks4u/blob/8caafe8d62e21ed2859686405563be8e24af761e/MediaWiki/Arquitectura%20Con%20Estrangler.png)


Nginx es el único punto de entrada al sistema. Cuando el cliente hace una petición, Nginx evalúa la URL y decide a quién enrutarla: las rutas `/api/v1/*` siguen llegando al monolito Django como siempre, sin ningún cambio. Las rutas `/api/v2/licensing/` son interceptadas y redirigidas exclusivamente al microservicio Flask, que opera de forma completamente aislada con su propio proceso y almacenamiento. Ninguno de los dos servicios es accesible directamente desde el exterior, todo el tráfico pasa obligatoriamente por Nginx.
