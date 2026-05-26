# Entrega 2 — Arquitectura Microservicios

- Proyecto: Tracks4u 
- Equipo: Dorian Guisao y Miguel Angel Garcia


---

## 1. Correcciones Entrega 1

| # | Corrección solicitada | Responsable | Estado |
|---|---|---|---|
| 1 | Agregar API view para licensing | Dorian | Completado |
| 2 | Mejorar frontend general del proyecto | Miguel | Completado |

---

## 2. Arquitectura


### Diagrama general

![Diagrama de arquitectura](https://github.com/DorianAlejandroGuisaoO/Taller1_P1/blob/4eead357f5e0b9ba752a71183da60871dc6ece44/media/movie/images/diagrama_arquitectura_tracks4u_v3.svg)

El sistema corre completamente dentro de una instancia EC2 orquestada con Docker Compose. Nginx actúa como API Gateway y es el único punto de entrada público en el puerto 80, enrutando el tráfico según la ruta: las peticiones generales van al monolito Django, /api/v2/licensing/ al microservicio Flask de licencias, y /charts/ junto con /api/v2/charts/ al microservicio Flask de charts.
Los dos microservicios Flask fueron extraídos del monolito siguiendo el patrón estrangulador. flask_charts se comunica con Django directamente a través de la red interna de Docker vía /internal/charts/, sin pasar por Nginx. Para las tareas en segundo plano, Django encola trabajos en Redis y Celery los procesa de forma asíncrona.

Nota: El diagrama fue realizado con ayuda de la IA. 

### Componentes principales

| Componente | Rol | Tecnologia | Puerto |
|---|---|---|---|
| nginx | API Gateway / reverse proxy | nginx:alpine | 80 |
| django-web | Monolito principal | Django + SQLite | 8000 |
| flask_licensing | Microservicio de licencias | Flask | 5000 |
| flask_charts | Microservicio de charts y metricas | Flask | 5001 |
| celery-worker | Procesamiento de tareas asincronas | Celery | — |
| redis | Message broker y backend de resultados | redis:7-alpine | 6379 |

### Migraciones del monolito (Patron Estrangulador)

Las siguientes funcionalidades fueron aisladas de Django y migradas a microservicios Flask independientes:

- **Licensing** → `flask_licensing` (puerto 5000)
- **Charts y metricas** → `flask_charts` (puerto 5001)

La comunicacion entre `flask_charts` y `django-web` ocurre unicamente dentro de la red Docker via `/internal/charts/`, sin exposicion publica.

### Ruteo Nginx

```nginx
location /charts/ {
    proxy_pass http://flask_charts:5001;
}

location /api/v2/charts/ {
    proxy_pass http://flask_charts:5001;
}

location /api/v2/licensing/ {
    proxy_pass http://flask_licensing:5000;
}

location / {
    proxy_pass http://django-web:8000;
}
```

---

## 3. Servicios e Integración

### API propia (endpoint expuesto)
**Endpoint:**  
**Respuesta ejemplo:**

### Servicio aliado (endpoint consumido)
**Equipo aliado:**  
**Endpoint:**  
**Dónde se muestra:**  

### API de terceros — Patrón Adapter
**API utilizada:**  
**Flujo:**  
<!-- Diagrama o descripción -->

---

## 4. Infraestructura

### **EC2:** 
### **Servicios Docker Compose:** 

| Servicio | Imagen | Puerto interno |
|---|---|---|
| nginx | nginx:alpine | 80 |
| django-web | build: . | 8000 |
| flask_licensing | build: ./flask_licensing | 5000 |
| flask_charts | build: ./flask_charts | 5001 |
| celery-worker | build: . | — |
| redis | redis:7-alpine | 6379 |
 

---

## 5. Resiliencia, UX e Internacionalizacion

### i18n

Soporte bilingüe completo en español e inglés implementado mediante `django.middleware.locale.LocaleMiddleware` y `gettext`. Ningún texto está quemado en los templates; todas las cadenas pasan por el sistema de traducción.

### Tareas asíncronas — Celery + Redis

| Tarea | Descripcion | Canal |
|---|---|---|
| Enviar Notif. Track Subido | Envio de notificaciones via SMTP a Mailtrap | default |

### Auditoría UX

Se realizó una revisión general del frontend aplicando mejoras de consistencia visual, navegación y formularios. Todos los cambios fueron implementados como corrección de la Entrega 1.