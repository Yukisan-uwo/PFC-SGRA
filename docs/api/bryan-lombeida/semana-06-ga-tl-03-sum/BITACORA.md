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
- Al cierre de esta etapa quedaban pendientes la colección de Postman y el informe breve en LaTeX con su PDF.

### Uso de IA

Se utilizó OpenCode con GPT-6.2 Sol como apoyo la revisión que todo este correcto,revision del contrato OpenAPI.

### Evidencias

- **Contrato:** [YAML exportado](docs/api/openapi.yaml).
- **Captura final:** [Validación en Swagger Editor](evidencias/01-validacion-swagger.png).

### Tiempo dedicado

1 hora.

## 4 de diciembre de 2026 — Colección y evidencias en Postman Web

**Integrante participante:** Bryan Lombeida.

### Actividades realizadas

- Se preparó una colección con las cinco operaciones de `openapi.yaml` y 34 ejemplos de respuesta. Se comprobó la coincidencia de los códigos HTTP y los cuerpos de respuesta con el contrato.
- Se creó el entorno `SGRA-Local`, con `baseUrl` para la dirección del servicio y `token` vacío, configurado como variable secreta. La colección usa autenticación Bearer mediante `{{token}}`.
- Se importaron la colección y el entorno en Postman Web. Se verificaron la lista de operaciones, las variables del entorno, la configuración Bearer y un ejemplo guardado de aceptación de una solicitud con su respuesta `200 OK`.

### Resultados y pendientes

- Los JSON y cuatro capturas de Postman quedaron incorporados a la carpeta del taller. Las respuestas son ejemplos del contrato; no se ejecutaron peticiones contra el servicio.
- Al cierre de esta etapa quedaba pendiente el informe breve en LaTeX y su PDF compilado.

### Uso de IA

Se utilizó OpenCode con GPT-6.2 Sol como apoyo para preparar y verificar los JSON.

### Evidencias

- **Archivos de Postman:** [Colección](docs/api/SGRA.postman_collection.json) y [entorno](docs/api/SGRA.postman_environment.json).
- **Capturas:** [Cinco operaciones](evidencias/02-coleccion-postman.png), [variables del entorno](evidencias/03-entorno-postman.png), [autenticación Bearer](evidencias/04-autenticacion-bearer.png) y [ejemplo de solicitud y respuesta](evidencias/05-ejemplo-solicitud-respuesta.png).

### Tiempo dedicado

1 hora.

## 4 de diciembre de 2026 — Informe breve y README del taller

**Integrante participante:** Bryan Lombeida.

### Actividades y resultados

- Se redactó el informe con las decisiones de diseño REST, la tabla de las cinco operaciones y sus requisitos, los aportes individuales y la declaración de uso de IA. La tabla de aportes resume el trabajo de cada commit publicado y enlaza directamente a él. Se contrastaron las decisiones técnicas con cinco fuentes externas de 2022 a 2026 y se incorporaron citas en formato IEEE.
- Se compiló el informe con pdfLaTeX y Biber y se comprobó que el PDF tiene dos páginas y que las citas se resuelven.
- Se añadió el README con el inventario de la entrega, la compilación del informe y la revisión de los ejemplos en Postman Web.

### Uso de IA

Se utilizó OpenCode con GPT-6.2 Sol como apoyo para contrastar las afirmaciones con los archivos de la entrega y apoyar la redacción y revisión del informe y del README.

### Evidencias

- **Informe:** [fuente LaTeX](docs/main.tex), [bibliografía](docs/referencias/referencias.bib) y [PDF compilado](docs/main.pdf).
- **Guía de la entrega:** [README](README.md).

### Tiempo dedicado

45 minutos.