# Estructura de Carpetas



# Diagrama de secuencias 


![dIAGRAMA](https://github.com/miguelangel17z/tracks4u/blob/e9dd4b040bc4ca66827538209d0a07690b0d72ac/MediaWiki/Diagrama_Seq_Crear_Track_POST.png)

El proceso inicia cuando el cliente envía un POST con los datos del track. La capa de presentación (TrackCreateAPIView) recibe la petición y delega la validación al TrackSerializer. Si los datos son inválidos, se retorna inmediatamente un 400 BAD REQUEST. Si son válidos, la APIView llama a serializer.save() que persiste el track en la base de datos.

Con el track ya creado, la capa de lógica de negocio entra en acción. TrackCreatorService recibe la instancia del track y delega la notificación a TrackNotificationService, manteniéndose ajeno a cómo ni a quién se notifica.

En la capa de notificación, TrackNotificationService solicita a NotificationFactory el notificador adecuado (en este caso EmailNotifier), siguiendo el patrón Factory. El notificador construye el mensaje usando el template track_uploaded y lo envía via SMTP. Si el envío falla, el error se registra en el log pero no interrumpe el flujo principal.

Finalmente, el control regresa a la APIView que responde al cliente con un 201 CREATED y los datos del track recién creado.

# Justificación Escalabilidad (API Gateway)