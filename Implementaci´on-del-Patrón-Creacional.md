## Implementación del patrón Builder

El `LicenseBuilder` es responsable de:
- Recibir los datos necesarios para la licencia de forma progresiva (`user`, `track`, `license_type`)
- Validar que la información requerida esté completa y sea válida
- Construir y persistir la entidad `License`

En la **Logica de negocio** esto es importante ya que se le asignara una licencia a un 'track' relacionando a un usuario especifico cuando realice una compra.

![alt](https://github.com/miguelangel17z/tracks4u/blob/main/MediaWiki/diagramaBuilder.png)

Pruebas con html basico:
![alt](https://github.com/miguelangel17z/tracks4u/blob/main/MediaWiki/pruebaBuilder.jpeg)