# Estructura de Carpetas

## Patrón General

El proyecto sigue el patrón de **Django apps modulares por dominio de negocio**. Cada app representa un dominio independiente con su propia lógica, endpoints y templates, de forma que pueda entenderse, modificarse y probarse sin tocar el resto del sistema.

## Estructura

```
tracks4u/   → configuración global del proyecto
users/      → dominio de autenticación y perfiles
tracks/     → dominio del catálogo de beats
payment/    → dominio de licencias y pagos
media/      → archivos subidos por usuarios
```

## Justificación por App

**`tracks4u/`** — único lugar con conocimiento global del proyecto. Las apps no se conocen entre sí, se conectan a través de este núcleo.

**`users/`** — agrupa todo lo relacionado con autenticación. Su subcarpeta `api/` separa los endpoints REST de los templates, cumpliendo con SRP.

**`tracks/`** — la subcarpeta `infra/notifications/` separa infraestructura de lógica de negocio. Las reglas de dominio no saben cómo se envía una notificación.

**`payment/`** — la subcarpeta `domain/` contiene lógica de negocio pura independiente de Django usando patrones de diseño como builder, lo que permite testearla de forma aislada siguiendo Clean Architecture.

**`media/`** — separado del código fuente para poder migrarlo a un storage externo sin modificar la aplicación.

## Conclusión

Nuestraa estructura busca **alta cohesión dentro de cada app y bajo acoplamiento entre apps**. Esto hace el sistema predecible, fácil de mantener y seguro de modificar.



# Diagrama de secuencias 


![dIAGRAMA](https://github.com/miguelangel17z/tracks4u/blob/e9dd4b040bc4ca66827538209d0a07690b0d72ac/MediaWiki/Diagrama_Seq_Crear_Track_POST.png)

El proceso inicia cuando el cliente envía un POST con los datos del track. La capa de presentación (TrackCreateAPIView) recibe la petición y delega la validación al TrackSerializer. Si los datos son inválidos, se retorna inmediatamente un 400 BAD REQUEST. Si son válidos, la APIView llama a serializer.save() que persiste el track en la base de datos.

Con el track ya creado, la capa de lógica de negocio entra en acción. TrackCreatorService recibe la instancia del track y delega la notificación a TrackNotificationService, manteniéndose ajeno a cómo ni a quién se notifica.

En la capa de notificación, TrackNotificationService solicita a NotificationFactory el notificador adecuado (en este caso EmailNotifier), siguiendo el patrón Factory. El notificador construye el mensaje usando el template track_uploaded y lo envía via SMTP. Si el envío falla, el error se registra en el log pero no interrumpe el flujo principal.

Finalmente, el control regresa a la APIView que responde al cliente con un 201 CREATED y los datos del track recién creado.

# Justificación Escalabilidad (API Gateway)


El sistema está construido de forma que cada funcionalidad principal vive en su propia app independiente: tracks maneja todo lo relacionado con la música, users se encarga del registro y autenticación, y payment gestiona las licencias y compras. Cada una de estas apps expone sus propias vistas, serializers y servicios sin depender de las otras para funcionar.

Esta separación es exactamente lo que se necesita para colocar un API Gateway al frente del sistema. Un API Gateway es simplemente un punto de entrada único que recibe todas las peticiones del cliente y las redirige a la parte del sistema que corresponde. En lugar de que el cliente conozca múltiples URLs, solo conoce una, y el gateway se encarga del resto.

En el estado actual del proyecto, el gateway podría distribuir el tráfico de la siguiente manera: las peticiones a /api/users/ irían al servicio de usuarios, donde ya se maneja login, registro y actualización de perfil con sus propios tokens de autenticación. Las peticiones a /api/tracks/ irían al servicio de tracks, que gestiona la subida, listado y reproducción. Las peticiones a /api/payment/ irían al servicio de licencias, que cuando esté completamente implementado manejará la lógica de compra con la pasarela de pagos real.

Otro aspecto que facilita esta escalabilidad es que la lógica de negocio está completamente separada de la capa HTTP. Los servicios como TrackCreatorService, AuthService o LicenseService no saben si la petición viene del gateway, de Postman o de un navegador. Esto significa que si en el futuro se decide dividir el sistema en microservicios independientes, cada app podría desplegarse por separado sin reescribir la lógica interna.