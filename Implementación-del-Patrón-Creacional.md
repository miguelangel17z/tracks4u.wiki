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