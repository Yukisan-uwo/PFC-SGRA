
# GA-TL-03 — Taller de diseño y documentación del API REST con OpenAPI 3

Diseño del contrato API REST del microservicio Refuerzos del Sistema de Gestión de Refuerzos Académicos (SGRA).

## Autor

- Zambrano Parraga Luis Mario
- Aplicaciones Distribuidas — ISR-701
- Séptimo semestre, paralelo A

## Contenido

- `docs/api/`: contrato OpenAPI, colección y entorno de Postman.
- `docs/main.tex`: informe del taller.
- `docs/main.pdf`: informe compilado.
- `docs/referencias/`: referencias bibliográficas.
- `evidencias/`: capturas de Swagger Editor y Postman.

## Compilación del informe

Se requiere una distribución LaTeX con pdfLaTeX, Biber, biblatex y estilo IEEE.

Desde la raíz del repositorio:

```bash
cd docs
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

## Validación

El contrato fue validado en Swagger Editor sin errores. La colección de Postman contiene cinco endpoints y 32 ejemplos de respuesta.

Los ejemplos corresponden al diseño del API, no a pruebas de ejecución del servicio.

## Proyecto de referencia (PFC)

https://github.com/Yukisan-uwo/PFC-SGRA
