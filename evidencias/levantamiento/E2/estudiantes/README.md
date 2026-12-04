
# Levantamiento de información con estudiantes — E2

## 1. Información general

- **Proyecto:** Sistema de Gestión de Refuerzo Académico (SGRA).
- **Entrega:** TA-PFC-E2.
- **Actividad:** L01.1 — Diseñar y aplicar encuestas a estudiantes actuales.
- **Issue:** [#38](https://github.com/Yukisan-uwo/PFC-SGRA/issues/38).
- **Responsable:** Toaquiza Zambrano Belinda Betzabeth.
- **Fecha de aplicación:** 3 de diciembre de 2026.
- **Instrumento:** Encuesta digital mediante Microsoft Forms.
- **Participantes:** 14.
- **Tipo de levantamiento:** Exploratorio.

## 2. Objetivo

Identificar las experiencias, dificultades, necesidades y preferencias de los estudiantes respecto a la solicitud, programación, participación y seguimiento de los refuerzos académicos.

Los resultados permiten contrastar los requisitos funcionales establecidos durante E1 e identificar posibles modificaciones o ampliaciones para el SGRA.

## 3. Instrumento de recopilación

La encuesta se elaboró mediante Microsoft Forms y se difundió entre estudiantes universitarios, principalmente de la carrera de Software de la UTEQ.

El instrumento contiene 15 preguntas:

- Una pregunta de identificación mediante correo institucional.
- Preguntas cerradas de selección única y múltiple.
- Una pregunta de calificación de satisfacción.
- Una pregunta abierta opcional para sugerencias adicionales.

Se habilitó el acceso mediante enlace público, sin exigir el inicio de sesión, con el propósito de facilitar la participación.

**Formulario aplicado:**

https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=-DTT7caBYkCtOodmih4HTi3Dwz2oZfZNi3PH_KkCZe9UN1daMTFKVkVGMUpOM0NaNUdONUFYOVNEWC4u

## 4. Tratamiento de los datos

Las respuestas se exportaron desde Microsoft Forms para realizar su procesamiento y análisis descriptivo.

El conjunto publicado en este repositorio corresponde a una versión anonimizada.

El tratamiento contempla:

- Eliminación de correos electrónicos y demás datos identificativos.
- Eliminación de metadatos individuales innecesarios.
- Asignación de identificadores anónimos E01–E14.
- Conservación de las respuestas de selección múltiple.
- Conservación de las respuestas abiertas sin datos identificativos.
- Cálculo de frecuencias absolutas y porcentajes.

Los archivos CSV utilizan codificación UTF-8 con BOM, separador de punto y coma y coma decimal.

### 4.1. Tratamiento de la pregunta de satisfacción

La pregunta P6 se configuró mediante una escala de seis estrellas
en Microsoft Forms, debido a que la herramienta no permite
seleccionar directamente un valor de cero estrellas.

Para representar la escala de satisfacción de 0 a 5, se restó
una unidad a cada calificación original.

De esta manera, una estrella corresponde a 0 y seis estrellas
corresponden a 5.

Las 14 valoraciones se conservaron y se incluyeron en el cálculo
de frecuencias, porcentajes y medidas de tendencia central.

### 4.2. Preguntas de selección múltiple

Los porcentajes se calcularon respecto al número de participantes que respondieron cada pregunta.

Debido a que una persona puede seleccionar varias alternativas, la suma de porcentajes puede superar el 100 %.

Las opciones sin respuestas se conservan en los resultados descriptivos.

## 5. Inventario de evidencias

| Archivo o directorio | Contenido |
| --- | --- |
| `instrumento-encuesta.pdf` | Cuestionario aplicado mediante Microsoft Forms. |
| `respuestas-anonimizadas.csv` | Respuestas individuales sin datos identificativos. |
| `resultados-descriptivos.csv` | Frecuencias, porcentajes y estadísticos descriptivos. |
| `capturas/` | Evidencias auténticas de aplicación y recopilación. |
| `graficos/` | Visualizaciones estadísticas obtenidas de los resultados descriptivos. |

Los gráficos se presentan en formato PNG y PDF vectorial.

## 6. Principales hallazgos

- 11 de 14 participantes manifestaron haber necesitado apoyo académico al menos rara vez.
- 5 de 14 necesitaron apoyo, pero no solicitaron refuerzos.
- WhatsApp y los representantes del curso fueron los medios de coordinación más seleccionados.
- 6 de 14 participantes prefieren elegir entre varias opciones horarias propuestas por el docente.
- 8 de 14 consideran necesario poder cancelar su participación individual sin afectar a los demás estudiantes.
- 7 de 14 prefieren consultar refuerzos grupales y solicitar su incorporación.
- 9 de 14 consideran útil consultar los materiales compartidos por el docente.
- 9 de 14 consideran muy o sumamente útil proporcionar retroalimentación sobre la utilidad del refuerzo recibido.

## 7. Correspondencia con los requisitos

Los hallazgos se relacionan principalmente con los requisitos RF01, RF02, RF03, RF05, RF07, RF08, RF10, RF14 y RF15.

Las posibles ampliaciones identificadas incluyen:

- Selección entre propuestas horarias del docente.
- Retiro individual de sesiones confirmadas.
- Incorporación a refuerzos grupales existentes.
- Consulta de recomendaciones y actividades académicas.
- Retroalimentación estudiantil sobre la utilidad de las sesiones.

Estas necesidades constituyen propuestas sujetas a la validación del equipo mediante la actividad L01.3.

## 8. Limitaciones

La encuesta utiliza una muestra voluntaria no probabilística de 14 participantes.

Aunque la difusión se orientó principalmente a estudiantes de Software, también participaron estudiantes de otras carreras.

No se solicitaron datos sobre carrera, semestre o paralelo, con el propósito de reducir la extensión del instrumento y limitar la recopilación de información personal.

Por tanto, no es posible determinar la distribución exacta de los participantes por carrera ni generalizar los resultados a toda la población estudiantil.

Los resultados de satisfacción deben interpretarse considerando que no todos los participantes han solicitado refuerzos durante el periodo académico actual.

El levantamiento se orienta principalmente a necesidades funcionales. La revisión de los requisitos no funcionales se realizará conforme avance el proyecto.

## 9. Protección de datos

El archivo original exportado desde Microsoft Forms no se publica en el repositorio debido a que contiene correos electrónicos institucionales.

Las evidencias públicas se limitan a información anonimizada, resultados agrupados y capturas que no expongan datos personales.

## 10. Documentación y trazabilidad

- [Análisis del levantamiento estudiantil](../../../../docs/secciones/e2/contexto-estudiantes.tex).
- [Issue #38 — Encuestas a estudiantes](https://github.com/Yukisan-uwo/PFC-SGRA/issues/38).
- [Issue #96 — Validación de requisitos](https://github.com/Yukisan-uwo/PFC-SGRA/issues/96).
- [Issue #97 — Actualización del contexto y levantamiento](https://github.com/Yukisan-uwo/PFC-SGRA/issues/97).
