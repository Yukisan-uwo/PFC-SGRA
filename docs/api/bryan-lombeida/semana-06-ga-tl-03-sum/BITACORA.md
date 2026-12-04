## 4 de diciembre de 2026 — Contrato OpenAPI y validación del taller GA-TL-03

**Integrante participante:** Bryan Lombeida.

### Actividades realizadas

- Se realizaron las operaciones del taller al servicio de refuerzos académicos (MS01), con base en la matriz de microservicios y los requisitos funcionales.
- Se documentaron cinco operaciones: registrar una solicitud (RF01); listar solicitudes con filtros y paginación (RF02, RF06); consultar el detalle y la programación vigente (RF02, RF04, RF06); cancelar una solicitud pendiente (RF03); y aceptar o rechazar una solicitud como docente asignado (RF06, RF07).
- Se definieron esquemas y ejemplos de solicitud y respuesta, autenticación Bearer JWT y un formato común de errores basado en RFC 9457. Los ejemplos reutilizan la solicitud `301` para el registro, la consulta y la aceptación; emplean la `302` para la cancelación.
- Se consolidó el contrato OpenAPI 3.0.3 y se exportó a `docs/api/openapi.yaml`. Redocly CLI 2.87.0 validó sin errores la fuente modular y el archivo exportado con las reglas de la especificación.
- Se importó el archivo final en Swagger Editor y se comprobó que se mostraban las cinco operaciones sin errores visibles. La captura final muestra la fecha y hora del sistema: 4 de diciembre, 01:59 (UTC−05:00).

### Resultados y pendientes

- Se completaron los dos primeros puntos del taller: contrato y evidencia de validación. La comprobación cubrió el contrato, sin ejecutar las operaciones contra un servidor.
- Quedan pendientes la colección de Postman y el informe breve en LaTeX con su PDF. Los cambios quedaron en el repositorio local, sin commit ni push.

### Uso de IA

Se utilizó OpenCode con GPT-6.2 Sol como apoyo la revisión que todo este correcto,revision del contrato OpenAPI.

### Evidencias

- **Contrato:** [YAML exportado](docs/api/openapi.yaml).
- **Captura final:** [Validación en Swagger Editor](evidencias/01-validacion-swagger.png).

### Tiempo dedicado

1 hora.
