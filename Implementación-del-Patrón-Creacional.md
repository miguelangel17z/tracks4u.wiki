## Módulo: Procesamiento de Licencias

**Problema:**  
La creación de licencias implicaba validar datos del usuario, verificar el `track`, definir el tipo de licencia y guardar todo directamente desde la lógica principal, mezclando validaciones, reglas de negocio y persistencia en un solo lugar.

**Solución Arquitectónica:**

- **Services (app `payment`):**  
  En el caso de la app `payment`, la carpeta `services` centraliza la lógica de negocio. Allí se orquesta el flujo de creación de la licencia cuando un usuario realiza una compra, evitando sobrecargar las vistas o controladores.

- **Builder:**  
  `LicenseBuilder` permite construir la licencia paso a paso, asegurando que los datos requeridos estén completos antes de guardarla en base de datos.

---

## Implementación del patrón Builder

El `LicenseBuilder` es responsable de:

- Recibir progresivamente los datos necesarios (`user`, `track`, `license_type`).
- Validar que la información sea consistente y esté completa.
- Construir la entidad `License` de forma controlada.
- Persistir la licencia cuando todas las reglas de negocio se cumplen.

En la **lógica de negocio**, esto es importante porque garantiza que cada licencia quede correctamente asociada a un usuario específico y a un track determinado al momento de la compra, manteniendo el flujo organizado, desacoplado y fácil de mantener.

![alt](https://github.com/miguelangel17z/tracks4u/blob/main/MediaWiki/diagramaBuilder.png)

Pruebas con html basico:

![alt2](https://github.com/miguelangel17z/tracks4u/blob/main/MediaWiki/pruebaBuilder.jpeg)


## Módulo: Gestión de Tracks

- **Problema** 
La subida de tracks implicaba guardar el archivo, validar datos y enviar notificaciones por email, todo mezclado en la vista. Además, en desarrollo se necesitaba simular el envío de emails sin usar un servidor SMTP real, mientras que en producción se requería envío real de emails, en este caso como es una prueba se hizo a través de mailtrap. 

- **Solución Arquitectónica** 

- **Service Layer** 
Se creó `service.py` en la app tracks para orquestar el flujo de creación de tracks y separar la lógica de negocio de las vistas.

- **Factory Pattern** 
`NotificationFactory` decide qué tipo de notificador usar:
- **Modo MOCK**: Imprime el email en consola (desarrollo)
- **Modo REAL**: Envía emails reales a través de Mailtrap (producción)

El comportamiento se controla mediante la variable de entorno `NOTIFICATION_MODE`.

## Snippet Clave
```python
# services.py
class TrackService:
    @staticmethod
    def crear_track(title: str, audio_file, price: float, bpm: int, 
                   notificar_admin: bool = True) -> Track:
        track = Track.objects.create(
            title=title,
            audio_file=audio_file,
            price=price,
            bpm=bpm
        )
        
        if notificar_admin:
            TrackService._notificar_track_subido(track)
        
        return track
    
    @staticmethod
    def _notificar_track_subido(track: Track) -> bool:
        notificador = NotificationFactory.crear_notificador(
            tipo='email',
            template_type='track_uploaded'
        )
        
        contexto = {
            'title': track.title,
            'price': track.price,
            'bpm': track.bpm,
            'created_at': track.created_at.strftime('%Y-%m-%d %H:%M:%S')
        }
        
        return notificador.enviar(
            destinatario=settings.ADMIN_EMAIL,
            contexto=contexto
        )
```
```python
# notifications/factory.py
class NotificationFactory:
    @staticmethod
    def crear_notificador(tipo: str, template_type: str):
        mode = settings.NOTIFICATION_MODE
        
        if tipo == 'email':
            if mode == 'MOCK':
                return MockEmailNotifier(template_type)
            elif mode == 'REAL':
                return EmailNotifier(template_type)
```
### Pruebas: 

- **Modo MOCK:**

![alt](https://github.com/miguelangel17z/tracks4u/blob/8c1067eaca7995630f020ef5da6db61dc230bf25/MediaWiki/Prueba_MOCK_Notifi.jpeg)

- **Modo REAL:**

![alt](https://github.com/miguelangel17z/tracks4u/blob/8c1067eaca7995630f020ef5da6db61dc230bf25/MediaWiki/Prueba_REAL_Notifi.jpeg)



