# GA-TL-03 — Diseño y documentación de la API REST de refuerzos

Entrega del taller sobre el servicio de refuerzos académicos del SGRA (MS01). El [contrato OpenAPI 3.0.3](docs/api/openapi.yaml) describe cinco operaciones bajo `/api/v1`: registrar, listar, consultar, cancelar y aceptar o rechazar solicitudes.

## Autor

- Bryan Humberto Lombeida Escaleras
- Aplicaciones Distribuidas — ISR-701
- Ingeniería de Software, séptimo semestre, paralelo A

## Contenido

| Archivo | Contenido |
| --- | --- |
| [`docs/api/openapi.yaml`](docs/api/openapi.yaml) | Contrato OpenAPI de las cinco operaciones. |
| [`SGRA.postman_collection.json`](docs/api/SGRA.postman_collection.json) y [`SGRA.postman_environment.json`](docs/api/SGRA.postman_environment.json) | Colección de Postman y entorno `SGRA-Local`. |
| [`docs/main.tex`](docs/main.tex) y [`docs/main.pdf`](docs/main.pdf) | Fuente LaTeX e informe de dos páginas con justificación, trazabilidad, aportes individuales por commit y declaración de IA. |
| [`docs/referencias/referencias.bib`](docs/referencias/referencias.bib) | Fuentes técnicas externas de los últimos cinco años, citadas en formato IEEE. |
| [`evidencias/`](evidencias/) | Capturas de Swagger Editor y Postman Web. |
| [`BITACORA.md`](BITACORA.md) | Registro del diseño, la validación y la documentación de esta entrega. |

## Compilación del informe

Con una distribución LaTeX que incluya pdfLaTeX, Biber y `biblatex-ieee`, ejecuta desde la raíz de `PFC-SGRA`:

```bash
cd docs/api/bryan-lombeida/semana-06-ga-tl-03-sum/docs
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Las pasadas posteriores a Biber resuelven las citas y generan `main.pdf`.

## Validación y revisión en Postman

- **Swagger Editor:** la [captura final](evidencias/01-validacion-swagger.png) muestra las cinco operaciones sin errores visibles y la fecha y hora del sistema. La comprobación de Redocly se registra en la [bitácora](BITACORA.md).
- **Postman Web:** importa ambos JSON y selecciona `SGRA-Local`. La [colección](docs/api/SGRA.postman_collection.json) contiene cinco solicitudes y 34 ejemplos de respuesta. El [entorno](docs/api/SGRA.postman_environment.json) define `baseUrl` y deja `token` vacío. Puedes revisar los ejemplos guardados sin enviar peticiones.
- **Evidencias de Postman:** [colección](evidencias/02-coleccion-postman.png), [entorno](evidencias/03-entorno-postman.png), [autenticación Bearer](evidencias/04-autenticacion-bearer.png) y [ejemplo de solicitud y respuesta](evidencias/05-ejemplo-solicitud-respuesta.png). La respuesta que se ve en el ejemplo es parte del diseño del contrato.
