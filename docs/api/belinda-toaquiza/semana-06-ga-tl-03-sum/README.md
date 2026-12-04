
# GA-TL-03-SUM — Diseño y documentación del API REST con OpenAPI 3

[Volver al repositorio principal](../../../README.md)

## Datos identificativos

| Campo | Información |
|---|---|
| Universidad | Universidad Técnica Estatal de Quevedo |
| Facultad | Ciencias de la Computación |
| Carrera | Ingeniería de Software |
| Semestre y paralelo | Séptimo semestre, A |
| Asignatura | Aplicaciones Distribuidas |
| Docente | Ing. Gleiston Guerrero |
| Estudiante | Belinda Betzabeth Toaquiza Zambrano |
| Modalidad | Individual |
| Semana | 6 |
| Fecha | 4 de diciembre de 2026 |
| Proyecto | Sistema de Gestión de Refuerzo Académico (SGRA) |

## 1. Objetivo y alcance

Diseñar y documentar el contrato API REST del microservicio principal del SGRA mediante OpenAPI 3, como preparación para la entrega 2 del PFC (TA-PFC-E2) y la Práctica Experimental de la Unidad 2 (PE-U2).

El taller se centra en MS01 — Refuerzos, responsable del ciclo de vida de las solicitudes y sesiones de refuerzo académico.

El contrato constituye una propuesta individual basada en los requisitos funcionales, la arquitectura y las convenciones de diseño establecidas en la E2. No representa una implementación ejecutable ni sustituye al contrato general del equipo.

## 2. Entregables

| Entregable | Archivo |
|---|---|
| Contrato OpenAPI 3.0.3 | [openapi.yaml](docs/api/openapi.yaml) |
| Colección Postman | [SGRA.postman_collection.json](docs/api/SGRA.postman_collection.json) |
| Entorno Postman | [SGRA.postman_environment.json](docs/api/SGRA.postman_environment.json) |
| Informe compilado | [main.pdf](docs/main.pdf) |
| Código fuente LaTeX | [main.tex](docs/main.tex) |
| Referencias bibliográficas | [referencias.bib](docs/referencias/referencias.bib) |

## 3. Endpoints documentados

Ruta base: `/api/v1`.

| Método | Ruta | Descripción | Requisitos |
|---|---|---|---|
| POST | `/solicitudes` | Registrar una solicitud de refuerzo | RF01 |
| GET | `/solicitudes` | Listar solicitudes con filtros y paginación | RF02, RF06 |
| GET | `/solicitudes/{id}` | Consultar el detalle de una solicitud | RF02, RF04, RF06 |
| POST | `/solicitudes/{id}/cancelaciones` | Cancelar una solicitud pendiente | RF03 |
| POST | `/solicitudes/{id}/decisiones` | Aceptar o rechazar una solicitud | RF06, RF07, RF14 |

Todas las operaciones utilizan autenticación Bearer JWT y un formato uniforme de errores basado en RFC 9457 (`application/problem+json`).

Se conservan las convenciones de versionado, paginación, nomenclatura y trazabilidad definidas en la E2.

## 4. Validación del contrato

El contrato fue validado en Swagger Editor el 4 de diciembre de 2026, sin errores visibles en la interfaz.

Para reproducir la validación:

1. Acceder a https://editor.swagger.io/.
2. Importar el archivo `docs/api/openapi.yaml`.
3. Comprobar las operaciones, esquemas, respuestas y mecanismos de seguridad.

## 5. Colección Postman

La colección incluye las cinco operaciones documentadas en OpenAPI, con sus parámetros y ejemplos guardados de solicitud y respuesta.

Para revisar la colección:

1. Importar la colección y el entorno JSON en Postman.
2. Seleccionar el entorno SGRA — Entorno local (propuesto).
3. Expandir las operaciones y consultar sus ejemplos.

Variables principales:

- `baseUrl`: URL base propuesta para el API Gateway.
- `token`: variable destinada al token JWT.
- `crearSolicitudKey`: clave de idempotencia para creación.
- `cancelarSolicitudKey`: clave de idempotencia para cancelación.
- `decidirSolicitudKey`: clave de idempotencia para decisión.

Los ejemplos corresponden al diseño del contrato y no constituyen resultados de pruebas de ejecución contra un backend.

## 6. Evidencias

| Evidencia | Archivo |
|---|---|
| Validación en Swagger Editor | [01-validacion-swagger.png](evidencias/01-validacion-swagger.png) |
| Colección Postman | [02-coleccion-postman.png](evidencias/02-coleccion-postman.png) |
| Variables de entorno | [03-entorno-postman.png](evidencias/03-entorno-postman.png) |
| Autenticación Bearer JWT | [04-autenticacion-bearer.png](evidencias/04-autenticacion-bearer.png) |
| Ejemplo de solicitud y respuesta HTTP 201 | [05-ejemplo-solicitud-respuesta.png](evidencias/05-ejemplo-solicitud-respuesta.png) |

## 7. Compilación del informe

El informe utiliza pdfLaTeX, BibLaTeX y Biber con estilo bibliográfico IEEE.

Desde la carpeta `docs/` de este taller, ejecutar:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

El resultado se genera en `docs/main.pdf`.

## 8. Aportes individuales y autoría

**Responsable:** Belinda Betzabeth Toaquiza Zambrano.

| Commit | Aporte |
|---|---|
| [bd7c369](https://github.com/Yukisan-uwo/PFC-SGRA/commit/bd7c36938d126e00ba8fe2b3df7e2734cc40c727) | Diseño del contrato OpenAPI, colección y entorno Postman, validación y registro de evidencias. |
| [75d64b1](https://github.com/Yukisan-uwo/PFC-SGRA/commit/75d64b10eebf378b4267d587c35cce9391768902) | Documentación de decisiones REST, trazabilidad de requisitos, informe LaTeX y referencias bibliográficas IEEE. |

## 9. Uso de inteligencia artificial

Se utilizó ChatGPT (GPT-6.2) como apoyo para la corrección del contrato OpenAPI y la preparación de la documentación.

Para la búsqueda bibliográfica se empleó SciSpace y se contrastaron las referencias seleccionadas con fuentes oficiales.


## 10. Retroalimentación docente

Pendiente de revisión por parte del docente. Las observaciones y los cambios derivados se registrarán mediante el issue correspondiente en el repositorio del PFC.
