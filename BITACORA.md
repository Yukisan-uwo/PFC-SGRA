# Bitácora — SGRA, PFC

# Entrega 1 (E1) — Definición, requisitos y arquitectura base

**Periodo:** Semana 5.

## 18 de noviembre de 2026 — Revisión del issue #5

**Integrante responsable de la revisión:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Revisión de la documentación disponible

- Revisé el issue #5 y el aporte de Bryan en el commit `9c47573`. Los ADR documentan módulos, dependencias y alternativas del SGRA previo.
- Contrasté ese registro con la propuesta de comunicación de Khriz del commit `0f35cd1`. ADR-001 permanece en evaluación y ADR-002 registra una propuesta pendiente de validación.
- Identifiqué pendientes para completar el cierre del issue: registrar los acuerdos sobre alcance, reutilización, tecnologías, datos críticos y convenciones de documentación; completar la fecha y los asistentes reales de la sesión; y enlazar el primer bosquejo y la fotografía con integrantes y fecha visibles.

### Resultado

El aporte técnico de Bryan está registrado. El cierre del issue #5 queda pendiente de incorporar los acuerdos y las evidencias de la sesión que solicita su descripción.

## 17 de noviembre de 2026

**Integrantes participantes**

Mario Zambrano.

### Actividades realizadas

- Revisé los requisitos de la primera entrega del Proyecto Fin de Curso (PFC-E1) de Aplicaciones Distribuidas.
- Organicé la estructura inicial del repositorio para trabajar con el proyecto SGRA.
- Preparé el documento LaTeX con las secciones correspondientes a los 17 apartados solicitados en la actividad.
- Separé las secciones del documento en archivos `.tex` independientes para facilitar el trabajo de los integrantes.
- Reorganicé el archivo principal `main.tex` dentro de la carpeta `docs/`.
- Integré la configuración y los paquetes de LaTeX directamente en `main.tex`.
- Preparé las carpetas `src/`, `docs/`, `docs/adr/`, `docs/diagramas/` y `evidencias/`.
- Dejé creadas las plantillas de los archivos `ADR-001` y `ADR-002` para registrar posteriormente las decisiones arquitectónicas.
- Preparé el archivo `.gitignore` para evitar incluir archivos temporales de compilación y configuraciones locales.

### Problemas y comportamientos observados

Ningun problema observado, como es la base no tuve problemas

### Solución y recuperación

Todo bien

### Resultados obtenidos

- Se estableció una estructura inicial organizada para el desarrollo del PFC-SGRA.
- El documento LaTeX quedó dividido en secciones que permiten trabajar de manera independiente.
- Se prepararon los directorios destinados al código fuente, documentación, diagramas y evidencias.
- Se dejaron las plantillas ADR listas para completar cuando se definan las decisiones arquitectónicas.
- Se verificó la compilación inicial del documento LaTeX.
- La base quedó preparada para incorporarse al repositorio GitHub y continuar con el desarrollo de la primera entrega.

### Tiempo dedicado

4 horas y 23 minutos.

## 17 de noviembre de 2026 — Planificación de E1 y E2

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Revisé las rúbricas y preparé la planificación y el reparto de trabajo de E1 para el tablero **PFC-SGRA | Aplicaciones Distribuidas** en GitHub Projects.
- Detallé E1 en tareas principales y subtareas con responsables, archivos a editar, dependencias, fechas objetivo y criterios de cierre.
- Distribuí las tareas de análisis, implementación, documentación y revisión entre los cuatro integrantes. Asumí la coordinación de la planificación, el resumen ejecutivo y los trabajos relacionados de E1.
- Identifiqué las entrevistas y la trazabilidad del SGRA previo como insumos para E1. Incorporé una tarea para recuperar y verificar la evidencia original antes de vincularla con los requisitos reformulados.

### Acuerdos de trabajo

- Los roles orientan las responsabilidades. Los cuatro integrantes aportan a la documentación y a la revisión de la entrega.
- El equipo decidirá en conjunto qué reutilizar del SGRA previo, qué tecnologías emplear y qué convenciones seguir para diagramas, documentación y trazabilidad.

### Tiempo dedicado

1 hora.

## 17 de noviembre de 2026 — Búsqueda de normas y guías para E1

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Busqué normas y guías para el levantamiento de información, la redacción y trazabilidad de requisitos, los diagramas de arquitectura y los registros de decisiones (ADR). Contrasté las ediciones con los catálogos oficiales y revisé los PDF disponibles.
- Seleccioné cinco fuentes para el equipo. SWEBOK v4.0a orienta el levantamiento. ISO/IEC/IEEE 29148:2011 sirve para redactar requisitos verificables y enlazarlos con la evidencia. ISO/IEC 25010:2011 aporta el modelo de calidad para los requisitos no funcionales. Las figuras 1 y 2 del artículo de Atodiresei, Băutu y Băutu (2024) muestran ejemplos C4 de contexto y contenedores. La guía de AWS orienta la redacción de los ADR.
- Actualicé la bibliografía con las normas, guías y el artículo seleccionado para E1. Organicé las copias de consulta en `docs/referencias/PDFs_Fuentes/` y vinculé las referencias con las secciones del informe donde se aplicarán.

### Resultados obtenidos

- La bibliografía en `docs/referencias/referencias.bib` reúne las cinco fuentes seleccionadas. Cada cita quedó junto a la indicación pendiente de la sección del informe donde el equipo la utilizará.
- Verifiqué que el documento recompilado muestra las cinco referencias.

### Tiempo dedicado

1 hora.

## 17 de noviembre de 2026 — Registro técnico del SGRA

**Integrantes participantes:** Khriz Alexander Coronel Gomez, Bryan Humberto Lombeida Escaleras, Belinda Betzabeth Toaquiza Zambrano, Luis Mario Zambrano Parraga

### Actividades realizadas

- Se converso la estructura del backend y del frontend para identificar módulos, dependencias y mecanismos de comunicación.
- Registré el contexto y las alternativas de estilo arquitectónico en `docs/adr/ADR-001-estilo-arquitectura.md`.
- Registré el contexto y las alternativas de comunicación en `docs/adr/ADR-002-mecanismo-comunicacion.md`.
- Actualicé las secciones del informe que recogen estos registros.

### Decisiones

- El estilo arquitectónico se evalúa entre monolito modular por capas con SPA separada, microservicios por dominio y arquitectura orientada a eventos.
- El mecanismo de comunicación se evalúa entre REST/HTTP JSON síncrono, gRPC y mensajería asíncrona.
- Los registros técnicos se conservan en `docs/adr/` y se resumen en las secciones 8, 9 y 11 del informe.

### Problemas y comportamientos observados

Ninguno.

### Solución y recuperación

Sin incidencias.

### Resultados obtenidos

- Los dos ADR contienen el contexto técnico y las opciones consideradas.
- El informe incorpora los registros en las secciones correspondientes.

### Tiempo dedicado

2 horas.

## 18 de noviembre de 2026 — Documentación del contexto y problemática del SGRA

**Integrante participante:** Mario Zambrano.

### Actividades realizadas

- Revisé la documentación del SGRA desarrollada en semestres anteriores para recuperar información sobre el proceso de refuerzo académico en la UTEQ.
- Consulté el levantamiento de información realizado con coordinación académica, identificando las principales dificultades relacionadas con la disponibilidad docente, la comunicación y la organización de tutorías.
- Desarrollé los cuatro subapartados de `docs/secciones/03-contexto.tex`: organización y usuarios, proceso actual y consecuencias, interesados y necesidades, y levantamiento y trazabilidad.
- Elaboré dos tablas para identificar las necesidades de los interesados y relacionar los hallazgos de la entrevista con sus respectivas marcas de tiempo.
- Incorporé la referencia bibliográfica de la entrevista en `docs/referencias/referencias.bib` y revisé las citas utilizadas en el texto.
- Ajusté la presentación de las tablas en LaTeX y recompilé el documento para verificar su visualización.

### Problemas y comportamientos observados

Durante la compilación del documento, las tablas aparecían identificadas como «Cuadro» en lugar de «Tabla». También observé que la referencia de la entrevista no se mostraba correctamente debido a una diferencia entre la clave utilizada en el texto y la registrada en el archivo bibliográfico.

### Solución y recuperación

Se ajustó la configuración de LaTeX para mostrar la denominación «Tabla» y se corrigió la clave bibliográfica correspondiente. Después de recompilar el documento, las tablas y las citas se visualizaron correctamente.

### Resultados obtenidos

- Se completó la redacción inicial del apartado de contexto y planteamiento del problema del SGRA.
- Se identificaron las necesidades de los actores involucrados y las dificultades documentadas durante el levantamiento anterior.
- Se incorporaron dos tablas de apoyo para organizar los interesados y la trazabilidad de los hallazgos.
- Se verificó la presentación del contenido en el documento PDF.
- Los cambios quedaron registrados en GitHub y asociados al issue #9.

### Evidencias

- **Issue:** [#9 — Documentar el proceso actual y sus consecuencias](https://github.com/Yukisan-uwo/PFC-SGRA/issues/9).
- **Commit:** [773b0be — Desarrollar contexto y trazabilidad del SGRA](https://github.com/Yukisan-uwo/PFC-SGRA/commit/773b0be).
- **Archivos modificados:** `docs/secciones/03-contexto.tex`, `docs/referencias/referencias.bib`, `docs/main.tex` y `docs/main.pdf`.

### Tiempo dedicado

1 hora y 14 minutos.
## 18 de noviembre de 2026 — Segunda sesión del día: alcance, reutilización, tecnologías y datos críticos

**Integrantes participantes:** Khriz Alexander Coronel Gomez, Bryan Humberto Lombeida Escaleras, Belinda Betzabeth Toaquiza Zambrano, Luis Mario Zambrano Parraga.

### Actividades realizadas

- Revisé con el equipo el alcance del SGRA para E1 y la base funcional reutilizable.
- Acordamos los límites del sistema, los módulos que se reutilizan y la base tecnológica.
- Identificamos los datos críticos candidatos para el análisis de consistencia y disponibilidad.
- Registré los acuerdos en `docs/adr/ADR-000-alcance-reutilizacion-tecnologias.md` y en la sección 11 del informe.

### Acuerdos

- Alcance: estudiantes, docentes, coordinación y administración; autenticación, catálogos académicos, solicitudes, programación, asistencia, recursos, historial y administración de usuarios y roles. Quedan fuera de E1 los pagos, la videoconferencia integrada, la aplicación móvil nativa, el chat propio y la analítica predictiva.
- Reutilización: se conserva la organización por capas y dominios del backend, las funciones de refuerzo y seguridad y la estructura de la SPA por roles; se adaptan nombres, configuración y documentación al PFC.
- Tecnologías: Java 21, Spring Boot 4.0.3, Maven, Spring Data JPA, PostgreSQL, Spring Session, Angular 21, TypeScript 5.9, Bootstrap 5.3, Chart.js 4.5 y REST/HTTP JSON.
- Datos críticos: identidad y permisos, solicitudes, programación de sesiones, participantes, asistencia, recursos e historial.

### Evidencia de la sesión

![Captura de la reunión del 18 de noviembre de 2026](evidencias/Reunion-18-11-2026.png)

La captura muestra a los cuatro integrantes en la sesión y el tablero del proyecto; el reloj de la reunión indica 18/11/2026 23:48.

### Problemas y comportamientos observados

Ninguno.

### Solución y recuperación

Sin incidencias.

### Resultados obtenidos

- Los acuerdos de alcance, reutilización, tecnologías y datos críticos quedaron registrados en el ADR-000.
- El informe resume los acuerdos en la sección de registros de arquitectura.
- La sesión queda documentada con la captura de la reunión.

### Tiempo dedicado

1 hora.

## 19 de noviembre de 2026 — Recuperación y verificación de evidencias del levantamiento del SGRA

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Revisé las transcripciones del levantamiento anterior del SGRA y las referencias con enlaces a entrevistas, encuestas y conversaciones de validación.
- Recuperé de Google Drive cinco audios de entrevistas y tres consentimientos firmados. Revisé visualmente los consentimientos y comprobé su autorización para grabar voz y utilizar los audios con fines educativos.
- Organicé el material en `evidencias/levantamiento/E1/`, con carpetas de audios, consentimientos y fotografías. Preparé un inventario que relaciona cada entrevista con su participante, su archivo, su enlace y el respaldo de consentimiento disponible.
- Incorporé una copia de la documentación anterior y recuperé sus cinco transcripciones, conservando las intervenciones y las marcas de tiempo disponibles.
- Recuperé una fotografía del trabajo presencial con los interesados y la incorporé como evidencia referencial.
- Añadí al informe el Anexo A de evidencias del levantamiento y trazabilidad y el Anexo B con las transcripciones de las cinco entrevistas.
- Actualicé la bibliografía y las citas del contexto para enlazar la entrevista de coordinación. Registré también las fuentes de los consentimientos y el panel de resultados de la encuesta.
- Recompilé el documento después de integrar los cambios del equipo y comprobé las referencias y la presentación de los anexos.

### Problemas y comportamientos observados

La sección de contexto citaba la carpeta de validaciones posteriores en lugar del audio de la entrevista de coordinación. Las transcripciones de Angelita Bosquez y Daisy Nata carecen de marcas de tiempo. Los tres consentimientos recuperados muestran firmas, pero carecen de fecha de firma visible. Durante la compilación, la fuente monoespaciada configurada impedía generar el PDF y algunos enlaces largos se extendían fuera de los márgenes.

### Solución y recuperación

Corregí la referencia de la entrevista de coordinación, asocié las fuentes con identificadores de entrevista y conservé las preguntas y respuestas de las transcripciones sin agregar tiempos. Documenté las limitaciones de los consentimientos y las comprobaciones pendientes. Ajusté la fuente monoespaciada y los saltos de línea de los enlaces bibliográficos para completar la compilación.

### Resultados obtenidos

- Las cinco entrevistas, los tres consentimientos firmados y la fotografía referencial quedaron organizados y enlazados en el inventario.
- El informe incluye las evidencias y las cinco transcripciones en anexos consultables desde el índice.
- Se corrigió la trazabilidad bibliográfica del contexto hacia el audio de coordinación.
- El PDF recompilado tiene 24 páginas e incorpora los cambios del equipo.
- El inventario identifica como pendientes el cotejo de los fragmentos con los audios, la recuperación de las respuestas crudas de la encuesta y las comprobaciones de acceso y fechas que correspondan al issue #8.
- Los cambios del levantamiento quedaron registrados en GitHub y asociados al issue #8.

### Evidencias

- **Issue:** [#8 — Recuperar y verificar la evidencia original](https://github.com/Yukisan-uwo/PFC-SGRA/issues/8).
- **Commit:** [482f02e — Incorpora evidencias del levantamiento y transcripciones](https://github.com/Yukisan-uwo/PFC-SGRA/commit/482f02e).
- **Inventario:** [Evidencias del levantamiento](evidencias/levantamiento/E1/README.md).
- **Archivos modificados:** `README.md`, `docs/main.tex`, `docs/main.pdf`, `docs/referencias/referencias.bib`, `docs/secciones/03-contexto.tex`, `docs/secciones/17-referencias.tex`, `docs/secciones/18-evidencias.tex`, `docs/secciones/19-transcripciones.tex` y los archivos de `evidencias/levantamiento/E1/`.

### Tiempo dedicado

2 horas.

## 19 de noviembre de 2026 — Definición de requisitos no funcionales del SGRA

**Integrante participante:** Mario Zambrano.

### Actividades realizadas

- Revisé el issue #12 y los requisitos de calidad del SGRA para adaptarlos a la primera entrega del PFC de Aplicaciones Distribuidas.
- Desarrollé seis requisitos no funcionales en `docs/secciones/06-requisitos.tex`, relacionados con rendimiento, disponibilidad, usabilidad, compatibilidad entre navegadores, auditoría e integridad de la información.
- Establecí las características correspondientes de ISO/IEC 25010, las metas cuantificadas, las condiciones de evaluación y los métodos de prueba.
- Redacté las justificaciones de los seis requisitos, considerando su importancia para el funcionamiento y la gestión de refuerzos académicos.
- Incorporé una tabla de trazabilidad que relaciona los requisitos RNF01–RNF06 con sus identificadores de calidad RQA.
- Compilé el documento LaTeX con pdfLaTeX y Biber para revisar la presentación de las tablas, las justificaciones y la trazabilidad en el PDF.
- Realicé ajustes puntuales en la estructura de la tabla y en la redacción de la trazabilidad.

### Problemas y comportamientos observados

Durante la revisión del PDF observé que la tabla de requisitos no funcionales se distribuía en varias páginas y presentaba una separación excesiva de palabras debido al ancho de las columnas. También identifiqué que el título de la subsección quedaba separado del inicio de la tabla.

Además, quedó pendiente precisar algunos criterios de medición, especialmente las condiciones de ejecución y la duración de las pruebas de rendimiento.

### Solución y recuperación

Realicé ajustes en la distribución de las columnas y en el salto de página de la subsección. También corregí la descripción introductoria de la tabla de trazabilidad para relacionarla directamente con los requisitos no funcionales.

### Resultados obtenidos

- Se definieron los seis requisitos no funcionales solicitados en el issue #12.
- Cada requisito cuenta con una característica de calidad, una meta verificable y un método de prueba.
- Se incorporaron las justificaciones de los umbrales establecidos.
- Se añadió la tabla de trazabilidad entre los identificadores RQA y RNF.
- Se comprobó que el contenido desarrollado aparece en el documento PDF.
- Los cambios quedaron registrados en GitHub. El issue #12 permanece abierto hasta completar la revisión final de los criterios de medición.

### Evidencias

- **Issue:** [#12 — Definir seis requisitos no funcionales verificables](https://github.com/Yukisan-uwo/PFC-SGRA/issues/12).
- **Commit:** [7b67c86 — Definir seis requisitos no funcionales verificables](https://github.com/Yukisan-uwo/PFC-SGRA/commit/7b67c86785).
- **Archivo modificado:** `docs/secciones/06-requisitos.tex`.
- **Verificación:** compilación local del documento LaTeX y revisión visual de las tablas y justificaciones en el PDF.

### Tiempo dedicado

2 horas y 54 minutos.

## 19 de noviembre de 2026 — Actualización de la planificación y responsabilidades de E1

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Revisé la planificación existente con la rúbrica de E1 y actualicé 33 descripciones de issues para explicar qué deben hacer los integrantes, con quién necesitan coordinarse, por qué se realiza cada tarea y qué resultado permite cerrarla.
- Creé el issue #35 para elaborar entre los cuatro integrantes el boceto preliminar de C4. La actividad contempla discutir las vistas de contexto y contenedores, conservar el primer bosquejo y registrar los acuerdos y la fotografía de la sesión con integrantes y fecha visibles.
- Vinculé el boceto como sub-issue de arquitectura (#13) y lo ubiqué inmediatamente antes de la elaboración de los C4 formales (#15). Lo asigné a los cuatro integrantes y marqué su entrega como E1 en GitHub Projects.
- Aclaré el reparto de implementación y documentación. Khriz toma la iniciativa sobre el servicio que inicia la interacción (#20), con apoyo de Mario para integrar y probar la llamada al receptor. En la documentación de ejecución y las tres capturas (#34), Khriz redacta las instrucciones y Mario las comprueba desde un clon limpio y obtiene las capturas exigidas.
- Retiré del tablero los issues duplicados #21 y #33 y los desvinculé de la tarea principal #18. Conservé #20 para implementar el emisor y #34 para documentar la ejecución y obtener las capturas.

### Problemas y comportamientos observados

Algunas descripciones ofrecían poca orientación sobre la colaboración y el propósito de las tareas. El primer boceto grupal necesitaba una actividad propia antes de los diagramas formales. Los issues #21 y #33 se habían reincorporado al tablero y duplicaban actividades ya contempladas en #34 y #20, respectivamente.

### Solución y recuperación

Desarrollé las instrucciones de las actividades con explicaciones directas y criterios de cierre comprensibles. Organicé el boceto como una tarea grupal previa al C4 formal y aclaré las responsabilidades de Khriz y Mario en la demostración y su documentación. Retiré los duplicados del proyecto y de la relación de subtareas, conservando los issues en el repositorio.

### Resultados obtenidos

- El equipo dispone de descripciones más detalladas para ejecutar y revisar el trabajo de E1.
- El boceto preliminar está asignado a los cuatro integrantes y vinculado con las tareas de arquitectura y revisión de evidencias.
- Las subtareas de arquitectura quedaron ordenadas como #14, #35, #15, #16 y #17.
- Se aclaró la colaboración para la implementación del emisor, las instrucciones de ejecución y las tres capturas.
- La tarea #18 conserva las subtareas #19 (receptor), #20 (emisor) y #34 (documentación y capturas), sin los duplicados #21 y #33 en el tablero.

### Evidencias

- **Tablero:** [PFC-SGRA | Aplicaciones Distribuidas](https://github.com/users/Yukisan-uwo/projects/1/views/6).
- **Boceto grupal:** [#35 — Elaborar en grupo el boceto preliminar de C4](https://github.com/Yukisan-uwo/PFC-SGRA/issues/35).
- **Arquitectura:** [#13](https://github.com/Yukisan-uwo/PFC-SGRA/issues/13) y [#15](https://github.com/Yukisan-uwo/PFC-SGRA/issues/15).
- **Responsabilidades aclaradas:** [#20](https://github.com/Yukisan-uwo/PFC-SGRA/issues/20) y [#34](https://github.com/Yukisan-uwo/PFC-SGRA/issues/34).
- **Subtareas depuradas:** [#18 — Implementar y demostrar el esqueleto funcional](https://github.com/Yukisan-uwo/PFC-SGRA/issues/18).

### Tiempo dedicado

30 min.

## 20 de noviembre de 2026 — Investigación asistida de trabajos relacionados (issue #24)

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Revisé las referencias del documento anterior del SGRA y el archivo bibliográfico original para recuperar antecedentes sobre coordinación y seguimiento de tutorías universitarias.
- Utilicé la asistencia de Codex para buscar fuentes de acceso libre y contrastar sus datos con las publicaciones originales.
- Preparé una selección inicial de EPIS–UNH, AsesoraMe y un prototipo de tutorías de la Universidad Técnica de Cotopaxi. Los dos últimos se sustituyeron posteriormente.
- Depuré las referencias seleccionadas, corregí la autoría de `Rojas2023` y distinguí artículos de revista, trabajos de congreso y tesis.
- Organicé las copias de consulta y el registro de criterios, enlaces, localizadores y verificaciones en `docs/referencias/`.
- Elaboré con asistencia las comparaciones iniciales en `docs/secciones/05-relacionados.tex` y comprobé las citas y su presentación mediante compilación y revisión visual del PDF.

### Problemas y comportamientos observados

El documento y el archivo bibliográfico anteriores presentaban discordancias entre citas y referencias, duplicados y tipos documentales incorrectos. La selección inicial requería ajustarse al idioma solicitado. Disponer de un DOI tampoco acreditaba por sí solo la indexación de una revista.

### Solución y recuperación

Contrasté las referencias seleccionadas con los textos completos y corregí sus metadatos sin importar toda la bibliografía histórica. Conservé los criterios y motivos de selección o descarte para seguir los cambios de la investigación. La actualización de los antecedentes por idioma se registra en la siguiente entrada.

### Resultados obtenidos

- Se preparó la investigación inicial del issue #24 con fuentes completas de acceso libre.
- Las referencias seleccionadas quedaron depuradas y vinculadas con sus PDF y localizadores.
- Se documentaron las inconsistencias encontradas en las fuentes anteriores.
- La investigación conto con asistencia de Codex; la revisión y aceptación por los integrantes permanecen pendientes.
- La elaboración de las comparaciones no equivale al cierre del issue #24: falta la verificación final de sus criterios bibliográficos y de revisión.

### Evidencias

- **Issue:** [#24 — Trabajos relacionados](https://github.com/Yukisan-uwo/PFC-SGRA/issues/24).
- **Registro de investigación:** [Selección de antecedentes](docs/referencias/seleccion-issue-24.json).
- **Archivos modificados:** `docs/secciones/05-relacionados.tex`, `docs/referencias/referencias.bib` y los PDF de consulta seleccionados.
- **Verificación:** contraste de metadatos y textos completos, compilación con pdfLaTeX y Biber y revisión visual del PDF.

### Tiempo dedicado

1 hora.

## 20 de noviembre de 2026 — Actualización de los trabajos relacionados

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Amplié la búsqueda con asistencia de Codex y SciSpace para incorporar dos antecedentes con texto completo en inglés.
- Sustituí AsesoraMe y el prototipo de Cotopaxi por ASP tutTrak, de Grigoryan, y TutorYuk, de Seah y colaboradores.
- Conservé EPIS–UNH como antecedente recuperado del trabajo anterior y contrasté la autoría, el año, el DOI y el contenido de los tres estudios seleccionados.
- Organicé los PDF completos y actualicé la bibliografía y la comparación del informe.
- Comprobé la inclusión de las revistas de ASP tutTrak y TutorYuk en DOAJ y registré la evidencia disponible.

### Problemas y comportamientos observados

Los dos antecedentes sustituidos no cumplian del todo como trabajos relacionados.

### Solución y recuperación

Seleccioné dos artículos con desarrollo completo y conservé EPIS–UNH. Retiré de la selección activa las referencias y copias de los trabajos sustituidos, manteniendo sus enlaces y motivos de descarte en el registro de investigación.

### Resultados obtenidos

- La selección funcional quedó integrada por EPIS–UNH, ASP tutTrak y TutorYuk.
- Los tres antecedentes tienen texto completo de acceso libre guardado en la carpeta de fuentes.
- ASP tutTrak y TutorYuk cuentan con DOI verificado y evidencia de inclusión de sus revistas en DOAJ.

### Evidencias

- **Issue:** [#24 — Trabajos relacionados](https://github.com/Yukisan-uwo/PFC-SGRA/issues/24).
- **Registro de investigación:** [Selección y actualización de antecedentes](docs/referencias/seleccion-issue-24.json).
- **Fuentes:** `Huaman-Rojas-2023-EPIS-UNH.pdf`, `Grigoryan-2024-ASP-tutTrak.pdf` y `Seah-2023-TutorYuk.pdf`, en `docs/referencias/PDFs_Fuentes/`.
- **Archivos modificados:** `docs/secciones/05-relacionados.tex` y `docs/referencias/referencias.bib`.

### Tiempo dedicado

40 min.



## 20 de noviembre de 2026 — Fundamentos teóricos y alternativas para la distribución del SGRA

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Utilicé Codex y SciSpace para investigar fuentes verificables de acceso libre sobre descomposición, modularidad, migración, propiedad de datos, comunicaciones, seguridad y operación de sistemas distribuidos.
- Contrasté las fichas bibliográficas con los textos completos, los metadatos de Crossref y otras fuentes originales cuando se detectaron discrepancias.
- Realicé con asistencia una revisión dirigida del código disponible del backend y frontend para identificar preguntas y dependencias pertinentes para el SGRA, sin ejecutar los sistemas ni atribuir resultados de pruebas.
- Incorporé el subapartado 5.6, «Fundamentos teóricos y alternativas para la distribución», al final de trabajos relacionados, con cuatro subapartados de teoría y comparación.
- Amplié la investigación inicial de tres a diez fuentes técnicas, con al menos tres referencias pertinentes para cada subapartado. Relacioné sus aportes y límites con preguntas del SGRA, sin seleccionar una arquitectura.
- Organicé los diez PDF técnicos y sus enlaces, huellas, metadatos y localizadores en el registro de investigación.
- Retiré del cuerpo del informe la explicación del proceso de búsqueda y conservé su trazabilidad en el registro y en esta bitácora. La búsqueda fue exploratoria, con publicaciones abiertas de 2022–2026; no se presenta como revisión sistemática exhaustiva.
- Simplifiqué la declaración de asistencia de Codex y SciSpace en un solo párrafo sobre su propósito en trabajos relacionados y fundamentos teóricos.
- Recompilé el documento con pdfLaTeX y Biber y revisé visualmente el contenido, las tablas, la declaración de IA y las referencias.

### Problemas y comportamientos observados

Algunas fichas de SciSpace omitían autores o presentaban datos diferentes de los textos originales; tampoco se obtuvo el PDF completo de todos los candidatos.

### Solución y recuperación

Amplié y contrasté las fuentes para respaldar cada subapartado. Corregí los metadatos con los originales, distinguí la copia arXiv de Bolanowski y colaboradores de su capítulo publicado y excluí candidatos sin PDF completo verificable. Conservé en los criterios del proyecto el uso de ISO/IEC 25010:2011 por su disponibilidad de consulta gratuita para el equipo.

### Resultados obtenidos

- El informe incluye teoría sobre descomposición y servicios, migración y datos, comunicaciones y criterios complementarios antes de decidir.
- Los cuatro subapartados cuentan con al menos tres fuentes pertinentes; los diez textos técnicos citados tienen PDF de consulta guardado.
- Se explican límites de transferencia de los estudios al SGRA, incluidos aislamiento de sagas, condiciones de los experimentos y garantías no evaluadas de mensajería.
- El PDF recompilado tiene 35 páginas y no presenta citas sin resolver. Persisten advertencias anteriores de maquetación en otras secciones.
- Los cambios del informe, las referencias, los PDF y los criterios del proyecto se publicaron en `main` mediante el commit `71572f6`. Esta bitácora quedó fuera de esa publicación.
- El mensaje de ese commit no incluyó `#24`; el registro bibliográfico sí conserva el enlace al issue. La revisión humana y el cierre del issue permanecen pendientes.

### Evidencias

- **Issue:** [#24 — Trabajos relacionados](https://github.com/Yukisan-uwo/PFC-SGRA/issues/24).
- **Commit:** [71572f6 — Documenta trabajos relacionados y fundamentos teoricos del SGRA](https://github.com/Yukisan-uwo/PFC-SGRA/commit/71572f6c95f046e1b45a975b7ef63ccbb40d62c3).
- **Registro de investigación:** [Análisis y fuentes técnicas](docs/referencias/analisis-arquitectura-sgra.json).
- **Archivos modificados:** `docs/secciones/05-relacionados.tex`, `docs/secciones/16-ia.tex`, `docs/referencias/referencias.bib`, `docs/main.pdf`, `AGENTS.md` y los PDF y registros de consulta.
- **Verificación:** compilación con pdfLaTeX y Biber, revisión visual, comprobación de citas y huellas de los PDF y contraste de la restauración de sección 7, requisitos y ADR mediante Git.

### Tiempo dedicado

50 min.

## 20 de noviembre de 2026 — Revisión de ADR-001 y justificación de la arquitectura distribuida

**Integrante participante:** No consignado en el registro de la actividad.

### Actividades realizadas

- Se revisó el borrador de ADR-001 y su correspondencia con los requisitos no funcionales, la consulta mínima de ADR-002 y el alcance acordado en ADR-000.
- Se contrastaron las afirmaciones del borrador con la bibliografía existente y se revisaron las referencias propuestas en la conversación sobre comunicación entre procesos, fallos parciales, entrega de mensajes, rendimiento y contención de fallos.
- Se actualizaron el ADR-001 y su resumen en el informe. Se diferenciaron los estilos arquitectónicos de la topología de despliegue y se presentó la mensajería asíncrona como un complemento, no como una cuarta alternativa excluyente.
- Se redactó la sección 7 como una justificación autónoma. Tras revisar el borrador,se redacto a partir de las necesidades del SGRA y dejar el reconocimiento de la investigación y el desarrollo iniciales en la sección 5.

### Problemas y comportamientos observados

El borrador comparaba un monolito limitado a un solo servidor con alternativas que no tenían la misma restricción. También usaba notas provisionales de «Afirmación a respaldar», y algunas afirmaciones requerían fuentes más directas. La sección 7 describia la propuesta para poder explicar directamente a partir de la separación entre la gestión de refuerzos y la provisión de datos académicos.

### Solución y recuperación

Para las fuentes de Fu y colaboradores y de van Steen y Tanenbaum se conservaron enlaces de consulta sin redistribuir los PDF.

### Resultados obtenidos

- El ADR-001 documenta como **propuesta** mantener el núcleo modular del SGRA e integrarlo con un SGA simulado mediante una API. No se presenta como una decisión aprobada ni como una arquitectura implementada.
- La sección 7 justifica la separación de responsabilidades sin depender del trabajo anterior. Vincula la propuesta con rendimiento, disponibilidad, integridad y auditoría, y distingue la consulta sintética de E1 de las pruebas necesarias para validar esos requisitos.
- Se incorporaron cinco entradas bibliográficas y se archivaron los PDF de Bonte, Botros y Tofan. Se dejó constancia de la asistencia de IA en el informe.
- El informe de 36 páginas se recompiló con pdfLaTeX y Biber. Se revisaron visualmente las páginas modificadas y se comprobó que no quedaran citas sin resolver.
- Quedan pendientes la aprobación del ADR por el equipo, la delimitación del SGA simulado y la validación de la propuesta mediante pruebas. No se registraron como actividades concluidas.

### Evidencias

- **Decisión propuesta:** [ADR-001](docs/adr/ADR-001-estilo-arquitectura.md).
- **Informe:** [sección 7](docs/secciones/07-justificacion.tex), [resumen de ADR](docs/secciones/11-adr.tex), [declaración de IA](docs/secciones/16-ia.tex) e [informe compilado](docs/main.pdf).
- **Fuentes:** [bibliografía](docs/referencias/referencias.bib) y [registro de investigación](docs/referencias/analisis-arquitectura-sgra.json), apartado `adr001_proposal_sources`.
- **Verificación:** compilación local con pdfLaTeX y Biber, revisión visual y comprobación de citas y huellas de los PDF archivados.

### Tiempo dedicado

4 horas.

## 20 de noviembre de 2026 — Reformulación de requisitos funcionales y trazabilidad del SGRA

**Integrante participante:** Mario Zambrano.

### Actividades realizadas

- Revisé el issue #11 y coordiné con Bryan la distribución de las cinco historias de usuario relacionadas con la atención y programación de refuerzos académicos.
- Revisé los requisitos funcionales del SGRA anterior y las entrevistas recuperadas para identificar las funcionalidades que se adaptarían al PFC.
- Redacté tres historias de usuario: RF06 (revisar y decidir solicitudes), RF08 (reprogramar sesiones) y RF10 (registrar una sesión realizada).
- Establecí criterios de aceptación para cada historia, considerando los permisos del docente, los estados de las solicitudes y sesiones, las validaciones y los resultados esperados.
- Incorporé las tres historias en `docs/secciones/06-requisitos.tex`, manteniendo la estructura de la tabla y los espacios correspondientes a los requisitos de los demás integrantes.
- Añadí una breve introducción sobre la reformulación de los requisitos a partir del levantamiento y del diseño funcional anterior del SGRA.
- Elaboré una tabla de trazabilidad que relaciona mis tres requisitos con sus identificadores originales, la entrevista ENT-02 y las condiciones de verificación.
- Revisé la estructura LaTeX después de encontrar problemas con el cierre y la ubicación de las tablas.
- Actualicé mi repositorio local para incorporar los cambios recientes del equipo y resolví un conflicto de Git relacionado con `docs/main.pdf`.
- Registré los cambios en GitHub mediante un commit referenciado al issue #11.

### Problemas y comportamientos observados

Durante la edición del documento se presentaron errores en LaTeX debido a la ubicación de la nueva tabla de trazabilidad y al cierre incorrecto de un entorno `longtable`.

También se produjo un conflicto de Git en `docs/main.pdf` al intentar incorporar cambios realizados por otros integrantes.

### Solución y recuperación

Se reorganizó la sección de requisitos para cerrar correctamente las tablas y ubicar la trazabilidad funcional después de los requisitos no funcionales, dentro de su apartado correspondiente.

Para solucionar el conflicto de Git, se conservó el trabajo realizado en `06-requisitos.tex` y se resolvió el conflicto del PDF sin descartar las historias de usuario.

### Resultados obtenidos

- Se incorporaron tres historias de usuario correspondientes a mi participación en el issue #11.
- Los requisitos RF06, RF08 y RF10 incluyen actor, necesidad, beneficio y criterios de aceptación verificables.
- Se documentó la correspondencia con los requisitos RF10, RP04 y RF16 del SGRA anterior.
- Se agregó una tabla de trazabilidad con referencias a la entrevista ENT-02 y sus fragmentos relacionados.
- Se conservó la estructura de los seis requisitos no funcionales desarrollados anteriormente.
- Los cambios quedaron publicados en GitHub y vinculados al issue #11.
- Queda pendiente incorporar las dos historias de Bryan y revisar el conjunto con los cinco requisitos del issue #10. Por este motivo, el issue #11 permanece abierto.

### Evidencias

- **Issue:** [#11 — Redactar cinco historias sobre atención y programación](https://github.com/Yukisan-uwo/PFC-SGRA/issues/11).
- **Commit:** [abede27 — Historias de usuario y trazabilidad](https://github.com/Yukisan-uwo/PFC-SGRA/commit/abede27ff74748374008ad6629664bee4038e01f).
- **Archivo modificado:** `docs/secciones/06-requisitos.tex`.
- **Fuentes de consulta:** requisitos funcionales del SGRA anterior y entrevista ENT-02, disponibles en el material recuperado del levantamiento.

### Tiempo dedicado

1 hora.

## 20 de noviembre de 2026 — Historias RF07 y RF09 y trazabilidad con el levantamiento

**Integrante participante:** Bryan Lombeida.

### Actividades realizadas

- Se incorporaron las historias de usuario RF07 (programar sesiones de refuerzo académico) y RF09 (registrar asistencia de los participantes), siguiendo el formato de RF06, RF08 y RF10.
- Se definieron criterios de aceptación para verificar los datos de programación, los solapamientos con otras sesiones activas del docente y el registro individual de asistencia sin cerrar la sesión.
- Se añadieron las filas de trazabilidad que relacionan RF07 con el RF11 del SGRA y RF09 con el RF15, además de la entrevista ENT-02 y los criterios de verificación.
- Se contrastaron los fragmentos pertinentes de la transcripción de Efraín Díaz con el audio mediante reconocimiento de voz local. Se registraron los intervalos como aproximados.

### Problemas y comportamientos observados

Las marcas de la transcripción localizaban los temas, pero no siempre abarcaban la respuesta completa. Además, la entrevista respalda la necesidad de programar sesiones y registrar asistencia, pero no especifica todas las reglas de validación.

### Solución y recuperación

Se ajustaron los intervalos de consulta a partir del audio y se distinguieron los hallazgos de la entrevista de los criterios de aceptación. También se mantuvo la separación entre aceptar una solicitud (RF06), programar la sesión inicial (RF07) y reprogramarla (RF08), y entre marcar asistencia (RF09) y cerrar la sesión (RF10).

### Resultados obtenidos

- RF07 y RF09 quedaron documentados con actor, necesidad, beneficio, criterios de aceptación y trazabilidad.
- El informe se recompiló con pdfLaTeX y Biber y se revisaron visualmente las páginas de ambas tablas. No quedaron citas sin resolver.
- Este trabajo completa la redacción de las dos historias asignadas, pero no acredita su implementación en el sistema ni el cierre del issue #11.
- En la captura del tablero del 21 de noviembre, los issues #10 (solicitud y seguimiento) y #11 (atención y programación) figuraban **En progreso**. El #14 (justificación de la distribución y ADR-001) figuraba **Completado**; ese estado corresponde a la tarea de documentación y no acredita la aprobación del ADR.

### Evidencias

- **Issue:** [#11 — Redactar cinco historias sobre atención y programación](https://github.com/Yukisan-uwo/PFC-SGRA/issues/11).
- **Informe:** [requisitos y trazabilidad](docs/secciones/06-requisitos.tex) e [informe compilado](docs/main.pdf).
- **Fuente del levantamiento:** [audio ENT-02](evidencias/levantamiento/E1/audios/efrain-diaz.mp3) y [transcripción](docs/secciones/19-transcripciones.tex). RF07: 01:26–02:23, 09:14–10:40 y 12:39–13:15; RF09: 16:45–17:04.
- **Evidencia del avance:** [captura del tablero de GitHub Projects del 21 de noviembre de 2026](evidencias/capturas%20de%20trabajo%20en%20equipo/avance-tablero-githubprojects-21112026.png).

### Tiempo dedicado

30 minutos.

## 21 de noviembre de 2026 — Historias de solicitud y seguimiento del SGRA (issue #10)

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Asumí la elaboración de las cinco historias del issue #10 y revisé su descripción junto con las cinco historias de atención y programación del issue #11.
- Consulté la sección de requisitos del documento original, la Tabla 41, los requisitos de proceso RP01 y RP03 y las historias HU-01 y HU-02.
- Revisé ISO/IEC/IEEE 29148:2011, apartados 5.2.5–5.2.8, para redactar requisitos identificables, claros, consistentes, verificables y sin decisiones de implementación innecesarias.
- Redacté RF01 (registrar solicitud), RF02 (consultar estado), RF03 (cancelar solicitud pendiente), RF04 (consultar detalle de sesión) y RF05 (consultar historial y recursos), con actor, necesidad, beneficio y criterios observables.
- Definí condiciones de acceso, validación y resultados para cada historia, incluyendo datos inválidos, consultas vacías, límites de archivos, cancelación tras cambio de estado y acceso a registros ajenos.
- Incorporé la trazabilidad con los requisitos anteriores, los pasajes de las transcripciones y las comprobaciones previstas. Diferencié las reglas del análisis funcional de las necesidades expresadas en entrevistas.
- Conservé la separación entre indicar disponibilidad al solicitar el refuerzo y confirmar la programación a cargo del docente en RF07. Unifiqué el estado Realizada con RF10 y HU-02.
- Ajusté RF01 con la aclaración del aviso al seleccionar una asignatura sin docente y el campo Horario de preferencia. Precisé que las solicitudes grupales se consultan desde la cuenta propia y solo quien las registró puede cancelarlas.
- Registré las fuentes, cláusulas normativas, adaptaciones y escenarios de comprobación en `docs/referencias/revision-issue-10.json`.
- Actualicé la declaración de asistencia y compilé el informe con pdfLaTeX y Biber para revisar las historias, tablas, citas y trazabilidad.

### Problemas y comportamientos observados

RF01–RF05 seguían como campos pendientes y faltaban sus filas de trazabilidad. El documento anterior utilizaba Completada en el catálogo y Realizada en HU-02; además, HU-01 incluía campos de programación que podían contradecir el reparto actual de acciones entre estudiante y docente. Las reglas de cancelación procedían del análisis funcional, por lo que no correspondía presentarlas como una petición literal de las entrevistas.

### Solución y recuperación

Reformulé las cinco capacidades con criterios de aceptación y dependencias explícitas. Utilicé Realizada de acuerdo con RF10, mantuve la programación a cargo del docente y conservé el origen documental de cada regla. Precisé el cómputo del motivo, el límite de 10 MB en bytes y las condiciones de los filtros para facilitar su comprobación. Revisé el conjunto sin modificar el contenido de RF06–RF10 ni los RNF.

### Resultados obtenidos

- Las cinco historias de solicitud y seguimiento quedaron redactadas y enlazadas con sus fuentes y criterios de verificación.
- RF01–RF10 forman un conjunto documental con identificadores únicos y separación entre acciones del estudiante y del docente.
- Se sustituyeron los pendientes de redacción y trazabilidad funcional por contenido verificable y se dejó registro de la revisión normativa.
- El informe recompilado contiene 43 páginas y no presenta citas sin resolver. Se revisaron visualmente las páginas modificadas; permanecen advertencias anteriores de otras secciones.
- Los escenarios describen comprobaciones futuras: no se ejecutaron pruebas funcionales del SGRA ni un nuevo cotejo auditivo de las entrevistas.
- Las cinco historias y sus registros de revisión se publicaron en `main` mediante el commit `39ab75a`, con referencia `refs #10` y sin cerrar el issue. La bitácora quedó fuera del commit.
- La elaboración documental de #10 está preparada para revisión. La comprensión del conjunto por los cuatro integrantes, exigida para cerrar el issue, permanece pendiente.

### Evidencias

- **Issue:** [#10 — Redactar cinco historias sobre solicitud y seguimiento](https://github.com/Yukisan-uwo/PFC-SGRA/issues/10).
- **Commit:** [39ab75a — Completa historias de solicitud y requisitos complementarios del SGRA (refs #10)](https://github.com/Yukisan-uwo/PFC-SGRA/commit/39ab75a5d7afb3252b4484820adc98c44bb8de05).
- **Coherencia con atención docente:** [#11](https://github.com/Yukisan-uwo/PFC-SGRA/issues/11).
- **Informe:** [requisitos y trazabilidad](docs/secciones/06-requisitos.tex) e [informe compilado](docs/main.pdf).
- **Revisión normativa y documental:** [registro del issue #10](docs/referencias/revision-issue-10.json).
- **Fuentes:** documento original, Tabla 41, pp. 77–78; RP01 y RP03, p. 90; HU-01 y HU-02, pp. 194–195. ISO/IEC/IEEE 29148:2011, apartados 5.2.5–5.2.8.
- **Levantamiento:** transcripciones ENT-01 (07:54, 11:28 y 13:24) y ENT-02 (14:04–14:13), sin nuevo cotejo de audio en esta actividad.
- **Archivos modificados:** `docs/secciones/06-requisitos.tex`, `docs/secciones/16-ia.tex`, `docs/main.pdf`, `docs/referencias/revision-issue-10.json` y `BITACORA.md`.

### Tiempo dedicado

50 min.


## 21 de noviembre de 2026 — Requisitos complementarios de roles, espacios y notificaciones

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Revisé los requisitos originales y las historias de gestión de espacios, coordinación, administración y notificaciones, junto con el alcance y la propuesta arquitectónica actuales.
- Incorporé RF11 para seguimiento de coordinación, RF12 para resolver reservas físicas, RF13 para administración y RF14 para notificaciones mediante Gmail.
- Añadí RF15 para la respuesta individual del estudiante a una reprogramación, diferenciando la decisión de participación del envío de la notificación.
- Precisé que el gestor atiende sesiones presenciales individuales y grupales y que el docente debe indicar Aula o Laboratorio al programarlas.
- Diferencié reasignar espacio, conservar el refuerzo En espera de espacio si falta reemplazo y cancelar la solicitud completa mediante confirmación explícita.
- Establecí que una aceptación basta para continuar una sesión reprogramada; si todos rechazan, el refuerzo pasa a Rechazada y libera su reserva. Las respuestas pendientes no se cuentan como rechazo.
- Desglosé RF13 en seis obligaciones identificadas para cuentas y permisos, parámetros internos, auditoría, respaldos, correo e identidad visual.
- Ajusté RF07–RF10 y la trazabilidad para conectar programación presencial, reserva, notificación, respuesta y asistencia. La cancelación del estudiante sigue limitada al solicitante; la del gestor se especifica por separado.
- Registré fuentes, aclaraciones, adaptaciones y escenarios de comprobación en `docs/referencias/revision-rf-complementarios.json` y actualicé la declaración de asistencia.

### Problemas y comportamientos observados

El original asignaba a coordinación la carga de datos académicos, mientras que el enfoque de SGA separado la sitúa como perfil de seguimiento. ADR-000 ya incluye al gestor, pero ADR-001 y el texto del C4 conservan referencias a cuatro actores o a una incorporación pendiente. Tampoco quedaban distinguidos el rechazo de una reserva, la reasignación de espacio y la cancelación completa del refuerzo. La respuesta a una reprogramación necesitaba reglas distintas del envío de correo.

### Solución y recuperación

Delimité coordinación a seguimiento y separé los datos académicos de origen SGA de la configuración local del refuerzo. Documenté las discrepancias de arquitectura sin modificar ADR ni C4. Definí decisiones de reserva y refuerzo por separado y añadí las respuestas individuales al horario vigente, con motivo opcional, sin reutilizar confirmaciones anteriores. Amplié la reprogramación de sesiones con programación existente para permitir resolver una falta de espacio, manteniendo las validaciones de horario.

### Resultados obtenidos

- El conjunto funcional queda ampliado a RF01–RF15, con seis obligaciones subordinadas a RF13.
- Los nuevos requisitos tienen actor, propósito, condiciones observables, origen documental y criterios de verificación.
- El gestor puede reasignar conservando el refuerzo o cancelar la solicitud completa; una reserva rechazada no cancela por sí sola la atención académica.
- Las notificaciones distinguen cambios del refuerzo, la reserva y la participación y contienen los datos vigentes de programación. Los fallos de envío no revierten el cambio de negocio.
- La sesión reprogramada exige al menos una aceptación y, si es presencial, un espacio confirmado para ejecutarse. Quien rechaza el horario no figura como ausente.
- Las aclaraciones de esta revisión se distinguen de las funciones documentadas en el sistema anterior. No se atribuye implementación ni ejecución de pruebas funcionales a los criterios redactados.
- El informe recompilado contiene 50 páginas, sin citas sin resolver. Se revisaron visualmente los requisitos, el desglose administrativo y la trazabilidad; se conservaron los RNF y los documentos de arquitectura.
- Los requisitos complementarios, sus ajustes de coherencia, el PDF y los registros se publicaron junto con las historias de #10 en el commit `39ab75a`. Esta actualización de la bitácora permanece únicamente local.
- Queda pendiente la revisión del conjunto por el equipo y la alineación de actores y permisos en los documentos de arquitectura.

### Evidencias

- **Issue relacionado:** [#10 — Redactar cinco historias sobre solicitud y seguimiento](https://github.com/Yukisan-uwo/PFC-SGRA/issues/10).
- **Commit:** [39ab75a — Completa historias de solicitud y requisitos complementarios del SGRA (refs #10)](https://github.com/Yukisan-uwo/PFC-SGRA/commit/39ab75a5d7afb3252b4484820adc98c44bb8de05).
- **Informe:** [requisitos y trazabilidad](docs/secciones/06-requisitos.tex) e [informe compilado](docs/main.pdf).
- **Registro:** [revisión de requisitos complementarios](docs/referencias/revision-rf-complementarios.json).
- **Fuentes previas:** catálogo RF13, RF18–RF20, RF24–RF35 y RP03, RP04, RP06, RP08 y RP09; historias HU-04–HU-07 del documento original.
- **Levantamiento:** ENT-01 (00:51–01:16, 06:44 y 13:24) y ENT-02 (01:37–02:20), según transcripciones recuperadas.
- **Verificación:** compilación y revisión visual del informe; los escenarios funcionales quedan como criterios para pruebas futuras.

### Tiempo dedicado

45 min.

## 21 de noviembre de 2026 — Bocetos preliminares C4 del SGRA (issue #35)

**Integrante participante:** Bryan Lombeida (elaboración de los bocetos).

### Actividades realizadas

- Se elaboraron dos bocetos del SGRA: **C4 nivel 1**, para representar el sistema, sus actores y la relación con el SGA externo; y **C4 nivel 2**, para representar la interfaz web, la API, la base de datos y las integraciones externas.
- Se organizaron los bocetos en `docs/diagramas/preliminares/` y se vinculó la captura de la sesión de diseño del 20 de noviembre.

### Problemas y comportamientos observados

Era necesario distinguir los bocetos antes de los diagramas formales. Además, los archivos tienen extensión `.drawio.png`: funcionan como imágenes de vista previa y conservan los datos editables del diagrama.

### Solución y recuperación

Se mantuvieron los bocetos en una subcarpeta identificada como preliminar y la captura de la sesión en `evidencias/`. Se comprobó que ambos PNG contienen los datos de diagrams.net, por lo que se pueden abrir allí para continuar la edición.

### Resultados obtenidos

- Quedaron disponibles los dos bocetos editables y la evidencia de la sesión.
- Los bocetos sirven de punto de partida para el issue #15. Queda pendiente revisar con el equipo la correspondencia entre las dos vistas, el alcance y los ADR antes de incorporar las figuras formales al informe.

### Evidencias

- **Issues:** [#35 — Elaborar en grupo el boceto preliminar de C4](https://github.com/Yukisan-uwo/PFC-SGRA/issues/35) y [#15 — Elaborar C4 nivel 1 y nivel 2](https://github.com/Yukisan-uwo/PFC-SGRA/issues/15).
- **Bocetos:** [C4 nivel 1 — Contexto](docs/diagramas/preliminares/c4-nivel-1-contexto-preliminar.drawio.png) y [C4 nivel 2 — Contenedores](docs/diagramas/preliminares/c4-nivel-2-contenedores-preliminar.drawio.png).
- **Sesión de diseño:** [captura del 20 de noviembre de 2026](evidencias/sesiones%20de%20dise%C3%B1o/sesion-diseno-preliminar-20112026.png).

### Tiempo dedicado

2 horas y media.

## 21 de noviembre de 2026 — Diagramas C4 formales e integración al informe (issue #15)

**Integrante participante:** Bryan Lombeida.

### Actividades realizadas

- Se prepararon las vistas formales de contexto y contenedores a partir de los bocetos del issue #35.
- Se cotejaron las vistas con ADR-001, ADR-002 y ADR-000 y con el inventario de comunicaciones del informe, con revision de un asistencia de IA para que todo este alineados y coherentes.
- Se exportaron ambas vistas a PDF y se incorporaron a la sección 8. Se recompiló el informe con pdfLaTeX y Biber y se revisaron visualmente las figuras.

### Problemas y comportamientos observados

Los rótulos de Groq todavía aludían a la validación de cargas, aunque ese flujo quedó fuera del alcance. La sección 8 enumeraba cuatro perfiles y el nivel 2 no identificaba por nombre los dos procesos de la demostración.

### Solución y recuperación

Se incorporaron los cinco perfiles al texto del informe y se precisó que coordinación realiza seguimiento, el SGA simulado proporcionaría datos académicos por API y Groq solo apoyaría la validación del formulario de solicitudes de refuerzo. Se añadió al nivel 2 un recuadro separado para la consulta sintética local entre `servicio-refuerzos` y `servicio-academico` por HTTP/JSON. Se conservaron por separado los bocetos, los editables formales y sus exportaciones.

### Resultados obtenidos

- Las dos vistas C4 quedaron incorporadas al informe. El nivel 2 diferencia las relaciones de la arquitectura propuesta de los procesos de la demostración.
- La compilación no dejó citas ni referencias sin resolver. La revisión documental no acredita que la arquitectura esté desplegada ni que se haya ejecutado la demostración.
- Queda pendiente confirmar la revisión grupal antes de cerrar el issue #15.

### Evidencias

- **Issues:** [#15 — Diagramas C4 formales](https://github.com/Yukisan-uwo/PFC-SGRA/issues/15) y [#35 — Bocetos preliminares](https://github.com/Yukisan-uwo/PFC-SGRA/issues/35).
- **Editables:** [C4 nivel 1 — Contexto](docs/diagramas/formales/c4-nivel-1-contexto-formal.drawio) y [C4 nivel 2 — Contenedores](docs/diagramas/formales/c4-nivel-2-contenedores-formal.drawio).
- **Informe:** [sección 8](docs/secciones/08-arquitectura.tex) e [informe compilado](docs/main.pdf#page=33).
- **Sesión de diseño:** [captura del 21 de noviembre](evidencias/sesiones%20de%20dise%C3%B1o/sesion-diseno-formal-21112026.png).

### Tiempo dedicado

2 horas.

## 21 de noviembre de 2026 — Implementación y pruebas del servicio académico receptor (issue #19)

**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.

### Actividades realizadas

- Revisé el contrato de comunicación del ADR-002 y los diagramas C4 formales para comprobar cómo se relaciona el servicio académico con la demostración distribuida de E1.
- Coordiné con Khriz el contrato REST que utilizarán ambos servicios.
- Generé el proyecto `servicio-academico` con Java 21, Spring Boot 4.0.10, Maven y Spring Web.
- Organicé el proyecto dentro de `src/servicio-academico/` y configuré su ejecución local en `127.0.0.1:8082`.
- Implementé el controlador `AsignaturaController.java` para atender la ruta `GET /api/asignaturas/{id}` utilizando datos sintéticos en memoria.
- Incorporé las validaciones necesarias para distinguir identificadores inválidos de asignaturas inexistentes.
- Ejecuté el servicio mediante Maven Wrapper y comprobé su funcionamiento con el navegador y comandos `curl.exe`.
- Organicé las capturas de configuración, ejecución y respuestas HTTP en `evidencias/Implementacion/`.
- Publiqué el código y las evidencias en GitHub mediante un commit relacionado con el issue #19.

### Problemas y comportamientos observados

Durante la preparación se identificó que el entorno tenía Java 25 como versión predeterminada, mientras que el proyecto requería Java 21. También fue necesario distinguir las dependencias de la arquitectura completa del SGRA de las necesarias para el esqueleto funcional de E1.
Spring Initializr ofrecía Spring Boot 4.0.10, una versión posterior a la 4.0.3 registrada en ADR-000.

### Solución y recuperación
Se configuró el proyecto con Java 21 y se comprobó que la aplicación arrancara con esa versión. Para la demostración se mantuvo únicamente Spring Web como dependencia funcional, ya que el servicio consulta datos sintéticos y no necesita persistencia ni autenticación.
Se utilizó Spring Boot 4.0.10, conservando la rama 4.0. Queda pendiente reflejar esta diferencia de versión en la documentación técnica del equipo.

### Resultados obtenidos

- El servicio académico arrancó correctamente en el puerto 8082.
- La consulta con ID `1` devolvió HTTP `200` y el JSON de la asignatura de demostración.
- La consulta con ID `0` devolvió HTTP `400` y el código `ID_INVALIDO`.
- La consulta con ID `abc` devolvió HTTP `400` y el código `ID_INVALIDO`.
- La consulta con ID `2` devolvió HTTP `404` y el código `ASIGNATURA_NO_ENCONTRADA`.
- Se conservaron las capturas de las pruebas manuales realizadas.
- El código fuente y las evidencias quedaron publicados en la rama `main`.

Las pruebas anteriores corresponden al servicio receptor ejecutado de forma independiente. No se realizaron todavía pruebas de comunicación entre los dos servicios ni pruebas automatizadas de los casos HTTP.
El issue #19 permanece abierto hasta comprobar la comunicación con el servicio emisor del issue #33.

### Evidencias

- **Issue:** [#19 — Implementar el servicio que atiende la interacción](https://github.com/Yukisan-uwo/PFC-SGRA/issues/19).
- **Commit:** [79dee54 — Implementar servicio académico receptor REST](https://github.com/Yukisan-uwo/PFC-SGRA/commit/79dee54ec2040ab0382c647c796f71730fd93691).
- **Código fuente:** `src/servicio-academico/`.
- **Controlador REST:** `src/servicio-academico/src/main/java/com/sgra/academico/AsignaturaController.java`.
- **Configuración:** `src/servicio-academico/src/main/resources/application.properties`.
- **Capturas:** `evidencias/Implementacion/`.
- **Registro de evidencias:** `evidencias/Implementacion/README-evidencias.md`.
- **Contrato utilizado:** `docs/adr/ADR-002-mecanismo-comunicacion.md`.

### Tiempo dedicado

57 minutos.

## 21 de noviembre de 2026 — Revisión de cierre de las historias de solicitud y seguimiento (issue #10)

**Integrante participante:** CORONEL GOMEZ KHRIZ ALEXANDER.

### Actividades realizadas

- Se revisaron las historias RF01–RF05, sus criterios de aceptación y su trazabilidad, sin cambiar el contenido de los requisitos.
- Se contrastaron las páginas PDF 77–78, 90 y 187–188 del documento original, los pasajes localizados de ENT-01 y ENT-02 y los apartados 5.2.5–5.2.8 de ISO/IEC/IEEE 29148:2011. Los archivos originales coinciden con las huellas SHA-256 del registro previo. Esta revisión no incluyó escucha de audios.
- Se comprobó que las quince historias principales del conjunto tienen identificadores únicos, que RF01–RF05 incluyen actor, necesidad y beneficio y que sus claves bibliográficas están definidas. Se cotejó el alcance estudiantil con la atención docente y con las ampliaciones de reservas, notificaciones y respuesta a reprogramaciones.
- Se revisaron visualmente las páginas físicas 14–16 y 27–28 del informe existente de 52 páginas. No se modificaron las fuentes LaTeX ni el PDF y no se realizó una nueva compilación.

### Resultado y procedencia de la confirmación

- La revisión documental no identificó cambios funcionales necesarios para los criterios de #10. Se conserva el alcance y las aclaraciones reales ya registradas.
- Ante la consulta expresa de si Belinda, Bryan, Mario y Khriz habían revisado RF01–RF05 y comprendido sus criterios, el usuario confirmó en el chat: «Sí, los cuatro ya la revisamos».
- La confirmación se registra como declaración del usuario. El asistente no observó una reunión ni acredita su fecha, duración, firmas o ejecución de pruebas funcionales.
- El detalle de las comprobaciones, las versiones consultadas y los límites queda en `docs/referencias/revision-issue-10.json`, apartado `completion_review`. La implementación y sus pruebas no forman parte del cierre documental de este issue.

### Evidencias

- **Issue:** [#10 — Redactar cinco historias sobre solicitud y seguimiento](https://github.com/Yukisan-uwo/PFC-SGRA/issues/10).
- **Contenido ya publicado:** [39ab75a — Historias y requisitos complementarios](https://github.com/Yukisan-uwo/PFC-SGRA/commit/39ab75a5d7afb3252b4484820adc98c44bb8de05).
- **Registro:** [revisión documental y confirmación del usuario](docs/referencias/revision-issue-10.json).

### Tiempo dedicado

No medido en esta revisión asistida.

## 21 de noviembre de 2026 — Implementación del servicio de refuerzos y pruebas de comunicación distribuida (issues #33 y #34)

**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.

### Actividades realizadas

- Asumí la implementación del servicio de refuerzos correspondiente al issue #33, además del servicio académico receptor que había desarrollado anteriormente.
- Revisé el contrato REST establecido en ADR-002 para mantener la comunicación entre ambos procesos.
- Generé el proyecto `servicio-refuerzos` con Java 21, Spring Boot 4.0.10, Maven y Spring Web.
- Incorporé el proyecto en `src/servicio-refuerzos/` y configuré su ejecución local en el puerto 8081.
- Implementé el controlador `ConsultaAsignaturaController.java` para recibir solicitudes mediante `GET /api/demo/asignaturas/{id}`.
- Utilicé `RestClient` para consultar por HTTP al servicio académico, que se ejecuta independientemente en el puerto 8082.
- Incorporé validaciones para identificadores no numéricos o no positivos y el tratamiento de respuestas de asignaturas inexistentes.
- Configuré tiempos de espera de conexión y lectura, además del manejo de errores cuando el servicio académico no responde.
- Ejecuté los dos servicios en terminales independientes y comprobé la comunicación mediante comandos `curl.exe`.
- Realicé pruebas con respuestas HTTP 200, 400, 404 y 503, además de comprobar la recuperación de la consulta tras reiniciar el servicio académico.
- Registré evidencias auténticas con el usuario de Windows, nombre del equipo, fecha, hora, puertos y respuestas HTTP.
- Publiqué el código y las capturas de integración en GitHub, vinculando el commit con los issues #33 y #34.

### Problemas y comportamientos observados

La implementación requería distinguir el funcionamiento independiente de ambos servicios y controlar los errores que pueden producirse cuando uno depende de otro mediante comunicación de red.
También fue necesario comprobar qué ocurría si el servicio académico dejaba de funcionar mientras el servicio de refuerzos continuaba ejecutándose.
La demostración se construyó sin una base de datos compartida, utilizando datos sintéticos en memoria, conforme al alcance mínimo acordado para E1.

### Solución y recuperación

Se implementó una comunicación síncrona REST/HTTP utilizando JSON. El servicio de refuerzos recibe las consultas, valida el identificador y realiza una petición al servicio académico.
Para controlar los fallos de dependencia, se configuraron tiempos de espera de conexión y lectura de un segundo cada uno. Cuando el receptor no está disponible, el emisor devuelve HTTP 503 en lugar de una respuesta exitosa incorrecta.
Durante la prueba se detuvo temporalmente el servicio académico, manteniendo activo el servicio de refuerzos. Posteriormente se reinició el receptor y se comprobó que las consultas volvían a responder correctamente, sin reiniciar el emisor.

### Resultados obtenidos

- Los dos servicios arrancaron independientemente en los puertos 8081 y 8082.
- La consulta mediante refuerzos con ID `1` devolvió HTTP 200 y el JSON de la asignatura sintética.
- La consulta con ID `0` devolvió HTTP 400 y el código `ID_INVALIDO`.
- La consulta con ID `2` devolvió HTTP 404 y el código `ASIGNATURA_NO_ENCONTRADA`.
- Al detener el servicio académico, el emisor devolvió HTTP 503 y el código `SERVICIO_ACADEMICO_NO_DISPONIBLE`.
- Tras reiniciar el receptor, la consulta volvió a devolver HTTP 200.
- Se registraron tres capturas principales de integración y evidencias complementarias de las pruebas.
- Los archivos quedaron publicados en la rama `main`.

Estas pruebas manuales evidencian comunicación síncrona entre dos procesos locales y el manejo de una indisponibilidad temporal. No acreditan alta disponibilidad, replicación, despliegue definitivo ni pruebas automatizadas completas.

### Actividades pendientes

- Documentar las instrucciones completas de ejecución en el `README.md` principal.
- Completar el apartado 14 del informe LaTeX con la descripción del esqueleto y las pruebas realizadas.
- Comprobar que otro integrante pueda reproducir los pasos desde un clon limpio.
- Revisar con el equipo la coherencia de las versiones y tecnologías utilizadas.
- Finalizar la verificación del issue #34 antes de cerrarlo.

### Evidencias

- **Issue #33:** [Implementar el servicio que inicia la interacción](https://github.com/Yukisan-uwo/PFC-SGRA/issues/33).
- **Issue #34:** [Documentar la ejecución y obtener tres capturas](https://github.com/Yukisan-uwo/PFC-SGRA/issues/34).
- **Commit:** [aa480609 — Implementación del servicio de refuerzos y comunicación REST](https://github.com/Yukisan-uwo/PFC-SGRA/commit/aa48060927644b957a7771a04588ddfd382b8290).
- **Código del emisor:** `src/servicio-refuerzos/`.
- **Código del receptor:** `src/servicio-academico/`.
- **Evidencias:** `evidencias/Implementacion/`.
- **Registro de integración:** `evidencias/Implementacion/README-integracion.md`.
- **Contrato técnico:** `docs/adr/ADR-002-mecanismo-comunicacion.md`.

### Tiempo dedicado

48 minutos.

## 21 de noviembre de 2026 — Documentación de ejecución reproducible del esqueleto (issue #19 y #34)

**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.

### Actividades realizadas

- Revisé los archivos del servicio académico y del servicio de refuerzos para documentar su funcionamiento y las condiciones necesarias para ejecutarlos.
- Actualicé el apartado «Ejecución del esqueleto» del `README.md` principal, que anteriormente conservaba una indicación pendiente de implementación.
- Documenté las dependencias utilizadas: Java 21, Spring Boot 4.0.10, Maven Wrapper y Spring Web MVC.
- Incorporé la configuración local de ambos servicios mediante sus respectivos archivos `application.properties`, diferenciando los puertos 8082 y 8081.
- Expliqué los comandos necesarios para iniciar cada servicio en una terminal independiente utilizando Maven Wrapper.
- Registré las rutas HTTP empleadas para comprobar la comunicación entre los procesos y las respuestas esperadas para los escenarios 200, 400, 404 y 503.
- Añadí el procedimiento para detener temporalmente el servicio académico, verificar la indisponibilidad desde refuerzos y comprobar la recuperación posterior.
- Incorporé enlaces a las tres capturas principales de integración y al registro complementario de evidencias.
- Revisé la descripción del repositorio para diferenciar el esqueleto ya implementado de las actividades que todavía corresponden a la integración final de E1.

### Problemas y comportamientos observados

El README todavía describía el repositorio como una plantilla inicial y señalaba que los servicios estaban pendientes de implementación, aunque ambos ya se encontraban publicados.
Además, las instrucciones debían permitir distinguir claramente qué servicio se inicia primero, qué puerto utiliza cada uno y cómo verificar las respuestas HTTP sin depender de herramientas adicionales.

### Solución y recuperación

Se organizó la documentación técnica siguiendo la secuencia de instalación, configuración, ejecución y comprobación.
Se incluyeron comandos específicos para Windows mediante PowerShell, así como las respuestas JSON esperadas de acuerdo con el contrato del ADR-002.
Las instrucciones se basaron en las pruebas manuales que realicé previamente.

### Resultados obtenidos

- Se redactaron instrucciones para iniciar ambos servicios desde el repositorio.
- Quedaron documentadas las dependencias mínimas y las configuraciones de los puertos 8081 y 8082.
- Se incorporaron procedimientos de comprobación para las respuestas HTTP 200, 400, 404 y 503.
- Se documentó la recuperación de la comunicación después de reiniciar el servicio académico.
- Se enlazaron las tres capturas principales requeridas para demostrar la ejecución y comunicación de los servicios.
- La documentación diferencia las pruebas locales ya realizadas de la verificación desde un clon limpio, que todavía está pendiente.

### Actividades pendientes

- Solicitar que otro integrante reproduzca las instrucciones desde un clon limpio.
- Completar `docs/secciones/14-esqueleto.tex` con la descripción de la implementación y las evidencias.
- Integrar las actualizaciones al PDF final del informe.
- Verificar los enlaces del video y las evidencias antes de cerrar el issue #34.

### Evidencias

- **Issue:** [#34 — Documentar la ejecución y obtener tres capturas](https://github.com/Yukisan-uwo/PFC-SGRA/issues/34).
- **README principal:** [README.md](README.md).
- **Servicio académico:** `src/servicio-academico/`.
- **Servicio de refuerzos:** `src/servicio-refuerzos/`.
- **Capturas:** `evidencias/Implementacion/07-integracion-http-200.png`, `08-integracion-http-400-404.png` y `09-integracion-consulta-entre-servicios.png`.
- **Registro complementario:** [README de integración](evidencias/Implementacion/README-integracion.md).
- **Contrato técnico:** [ADR-002](docs/adr/ADR-002-mecanismo-comunicacion.md).

### Tiempo dedicado

18 minutos.

## 21 de noviembre de 2026 — Integración del esqueleto funcional en el informe LaTeX (issue #34)

**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.

### Actividades realizadas

- Completé el apartado 14 del informe LaTeX, correspondiente al esqueleto funcional del SGRA.
- Documenté la estructura de los servicios académico y de refuerzos, incluyendo sus directorios, tecnologías y configuración.
- Expliqué la comunicación síncrona REST/HTTP entre ambos procesos, de acuerdo con el contrato establecido en ADR-002.
- Incorporé una tabla con los resultados de las pruebas manuales HTTP 200, 400, 404 y 503, así como la recuperación del servicio académico después de reiniciarlo.
- Añadí instrucciones para ejecutar ambos servicios mediante Maven Wrapper y comprobar la comunicación con `curl.exe`.
- Integré las tres capturas originales que muestran la ejecución de los servicios y las respuestas HTTP obtenidas.
- Compilé el informe LaTeX y revisé visualmente que las imágenes se mostraran correctamente, con sus títulos y numeración.
- Publiqué los cambios en GitHub mediante un commit relacionado con el issue #34.

### Problemas y comportamientos observados

Durante la integración fue necesario comprobar las rutas de las imágenes para que el informe pudiera encontrarlas desde las distintas ubicaciones de compilación.
También observé que, por la distribución del contenido, la primera captura se desplazaba a la página siguiente. Esto no impidió la visualización de las evidencias ni afectó la compilación.

### Solución y resultados obtenidos

Se incorporaron referencias a los archivos de evidencia conservados en el repositorio, manteniendo sus proporciones originales.
La revisión visual del PDF permitió comprobar que las tres capturas estaban insertadas y numeradas correctamente.
El apartado 14 quedó documentado con los componentes implementados, las pruebas realmente ejecutadas y sus limitaciones.

### Actividades pendientes

- Solicitar una reproducción de los pasos desde un clon limpio por otro integrante.
- Incorporar el enlace del video grupal cuando esté disponible.
- Revisar el PDF definitivo y comprobar la legibilidad de las evidencias.
- Completar la revisión del issue #34 antes de cerrarlo.

### Evidencias

- **Issue:** [#34 — Documentar la ejecución y obtener tres capturas](https://github.com/Yukisan-uwo/PFC-SGRA/issues/34).
- **Commit:** [73f1836 — Completar apartado 14 del esqueleto funcional E1](https://github.com/Yukisan-uwo/PFC-SGRA/commit/73f18360dafd46e7a541f56019e2dcd8a7dcacdb).
- **Documento:** `docs/secciones/14-esqueleto.tex`.
- **Capturas:** `evidencias/Implementacion/07-integracion-http-200.png`, `08-integracion-http-400-404.png` y `09-integracion-consulta-entre-servicios.png`.
- **Instrucciones:** `README.md`.
- **Contrato de comunicación:** `docs/adr/ADR-002-mecanismo-comunicacion.md`.

### Tiempo dedicado

20 minutos.

## 21 de noviembre de 2026 — Análisis CAP/PACELC con falta de conclusion (issue #17)

**Responsables del issue:** Bryan Lombeida.

### Actividades realizadas

- Se elaboró y se reviso coherencia de la matriz de datos críticos del SGRA: dónde se guarda cada dato, quién puede modificarlo, qué ocurre si falla la comunicación y qué decisión se tomaría si hubiera réplicas.
- Se cotejaron los resúmenes de los ADR con el C4 y se distinguió la arquitectura propuesta de lo que puede demostrar el esqueleto de E1.
- Se verificó en el POM del receptor académico que utiliza Spring Boot 4.0.10 con Java 21 y Maven. El informe y el C4 distinguen esa versión de la 4.0.3 prevista inicialmente para la API del SGRA.
- Se tituló y enlazó desde el texto la tabla del inventario de interacciones de la sección 9.

### Problemas y comportamientos observados

El diseño no define réplicas, por lo que no corresponde clasificar al SGRA completo como CP o AP. Las fuentes existentes respaldaban CAP y los fallos de comunicación, pero faltaba una referencia reciente que explicara directamente PACELC, a base de confirmacion de Mario para dar una conclusion del analisis.

### Solución y recuperación

Se separaron los fallos de comunicación del diseño actual de los escenarios hipotéticos con réplicas. Se añadió la revisión de Ahmed y colaboradores (2023) para PACELC y se situó cada cita junto a su afirmación. La sección 10 se simplificó para explicar las decisiones y sus consecuencias sin remitir a códigos de requisitos.

### Resultados obtenidos

- El informe incluye la propuesta de análisis por dato crítico y el ajuste de versión del receptor académico, sin extenderlo al emisor ni a toda la API.
- Se recompiló con pdfLaTeX y Biber y se revisaron visualmente la matriz, el C4 actualizado y la referencia a la tabla de comunicaciones. No quedaron citas ni referencias sin resolver.
- Queda pendiente revisar la matriz con Mario antes de cerrar el issue #17. No se realizaron pruebas nuevas de comunicación o replicación.

### Evidencias

- **Issue:** [#17 — Analizar CAP/PACELC y resumir los ADR](https://github.com/Yukisan-uwo/PFC-SGRA/issues/17).
- **Informe:** [inventario de interacciones](docs/secciones/09-comunicacion.tex), [análisis CAP/PACELC](docs/secciones/10-cap-pacelc.tex) e [informe compilado](docs/main.pdf).
- **Fuente:** [Ahmed et al. (2023)](docs/referencias/PDFs_Fuentes/Ahmed-2023-CAP-PACELC.pdf) y [registro de investigación](docs/referencias/analisis-arquitectura-sgra.json), apartado `issue17_cap_pacelc`.
- **Versión de E1:** [ADR-000](docs/adr/ADR-000-alcance-reutilizacion-tecnologias.md), [C4 de contenedores](docs/diagramas/formales/c4-nivel-2-contenedores-formal.drawio) y [POM del receptor académico](src/servicio-academico/pom.xml).

### Tiempo dedicado

2 horas y media.

## 21 de noviembre de 2026 — Actualización de ADR-002 y revisión del análisis CAP/PACELC (issues #16 y #17)

**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.

### Actividades realizadas

- Revisé el ADR-002 para comprobar que su contenido coincidiera con los dos servicios implementados y las pruebas realizadas durante E1.
- Actualicé el estado de ADR-002 a **Aceptado**, de acuerdo con la confirmación del equipo sobre el uso de REST/HTTP JSON como mecanismo de comunicación síncrona.
- Documenté el contrato implementado entre `servicio-refuerzos` y `servicio-academico`, incluyendo las rutas HTTP, los puertos y los resultados esperados.
- Actualicé las evidencias correspondientes a las pruebas HTTP 200, 400, 404 y 503, junto con la recuperación de la comunicación después de reiniciar el receptor.
- Corregí la descripción de los tiempos de espera para reflejar un segundo de conexión y otro de lectura, sin presentarlos como una garantía de latencia total.
- Revisé la matriz CAP/PACELC elaborada previamente por Bryan, considerando los datos críticos y las decisiones propuestas para cada uno.
- Añadí al apartado 10 del informe las prioridades de consistencia y disponibilidad, así como sus consecuencias para los usuarios del SGRA.
- Establecí como criterio de diseño priorizar la consistencia de las operaciones críticas, permitiendo información ligeramente desactualizada únicamente en consultas informativas bajo condiciones controladas.
- Actualicé el apartado 9 del informe para describir la comunicación REST como una decisión aceptada e implementada.
- Actualicé el resumen de ADR-002 en el apartado 11 y la información de los ADR en el README principal.
- Publiqué los cambios en GitHub mediante un commit relacionado con los issues #16 y #17.

### Problemas y comportamientos observados

Al revisar la documentación encontré diferencias entre el estado anterior del ADR-002 y la implementación existente. Algunas secciones todavía describían los servicios como una propuesta pendiente y mencionaban un presupuesto total de dos segundos que no había sido medido.
En el análisis CAP/PACELC fue necesario distinguir los fallos de comunicación de la demostración E1 de las particiones entre réplicas. El diseño del SGRA todavía no establece una arquitectura de replicación, por lo que no corresponde clasificar el sistema completo como CP o AP.
También fue necesario precisar cómo afectan las decisiones de consistencia, disponibilidad y latencia a los estudiantes, docentes y demás usuarios.

### Solución y resultados obtenidos

Se actualizó el ADR-002 con el contrato efectivamente implementado, las evidencias de comunicación y las limitaciones de las pruebas. Su aceptación se registró como una decisión arquitectónica, sin asumir que todos los requisitos no funcionales hayan sido verificados.
En el análisis CAP/PACELC se conservaron las decisiones propuestas por Bryan y se complementaron con una explicación de sus consecuencias para cada grupo de datos críticos.
Se priorizó la consistencia para permisos, validaciones académicas, solicitudes, reservas, asistencia y publicación de recursos. Para los reportes exclusivamente informativos se contempló la posibilidad de utilizar datos anteriores, identificando su fecha de actualización.
El informe y el README quedaron actualizados para reflejar las decisiones documentadas. Los cambios fueron publicados en la rama `main`.

### Actividades pendientes

- Solicitar a Bryan la revisión de las prioridades y la conclusión CAP/PACELC incorporadas en el apartado 10.
- Coordinar la actualización de ADR-000 y del diagrama C4 para distinguir las versiones tecnológicas previstas de las utilizadas en E1.
- Corregir el formato del bloque JSON de `09-comunicacion.tex` y comprobar nuevamente la compilación.
- Incorporar las evidencias originales de PE-U1 que correspondan al issue #16.
- Completar la reproducción independiente de los servicios desde un clon limpio.
- Verificar la coherencia de los documentos antes del cierre de los issues.

### Evidencias

- **Issue #16:** [Documentar comunicaciones y completar ADR-002](https://github.com/Yukisan-uwo/PFC-SGRA/issues/16).
- **Issue #17:** [Analizar CAP/PACELC y resumir los ADR](https://github.com/Yukisan-uwo/PFC-SGRA/issues/17).
- **Commit:** [eb5e017 — Actualización de ADR-002 y análisis CAP/PACELC](https://github.com/Yukisan-uwo/PFC-SGRA/commit/eb5e01728334a7c697b9cb09dd26866020290017).
- **ADR actualizado:** `docs/adr/ADR-002-mecanismo-comunicacion.md`.
- **Modelo de comunicación:** `docs/secciones/09-comunicacion.tex`.
- **Análisis CAP/PACELC:** `docs/secciones/10-cap-pacelc.tex`.
- **Resumen de decisiones arquitectónicas:** `docs/secciones/11-adr.tex`.
- **Documentación general:** `README.md`.

### Tiempo dedicado

35 minutos.

## 21 de noviembre de 2026 — Trazabilidad y redacción del anexo de levantamiento (issues #8 y #10)

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Revise el anexo de evidencias y los requisitos actuales frente al catálogo funcional, las reglas de proceso, las historias y las transcripciones del informe original del SGRA.
- Completé la tabla de origen de RF01–RF15 con el identificador de entrevista, el minuto o la pregunta, el hallazgo y las páginas del documento anterior que respaldan cada requisito.
- Diferencié las necesidades expresadas en las entrevistas de los requisitos derivados del análisis funcional del equipo y de los ajustes realizados para el PFC.
- Precisé que los audios y los consentimientos se cargaron en Drive el mismo día de su obtención. Incorporé las fechas de las entrevistas al anexo y a las referencias bibliográficas a partir de los registros de carga de los audios.
- Confirmé que las cinco transcripciones reproducen íntegramente las grabaciones y retiré los pendientes de cotejo del anexo y del inventario de evidencias.
- Ajusté la redacción del anexo para presentar directamente los antecedentes, las fechas y la trazabilidad, conservando las diferencias entre los requisitos originales y los actuales.
- Actualicé la declaración de asistencia de IA y recompilé el informe con pdfLaTeX y Biber. Revisé visualmente el anexo y comprobé que no quedaran citas ni referencias sin resolver.
- Publiqué los cambios con referencias a los issues #8 y #10, después de integrar los aportes recientes del equipo.

### Problemas y comportamientos observados

El anexo mantenía pendiente la relación entre entrevistas y requisitos, aunque la sección de requisitos ya contenía parte de esa trazabilidad. Algunos RF procedían del análisis funcional y necesitaban explicar su origen sin atribuirlos a una petición literal de entrevista. Los formularios de consentimiento carecen de fecha escrita y las transcripciones de ENT-03 y ENT-04 no incluyen minutos. Al publicar los cambios, la rama remota contenía nuevos aportes y se produjo un conflicto en el PDF compilado.

### Solución y recuperación

Se reunió la trazabilidad de los quince RF en una tabla con localizadores y hallazgos concretos. Para las entrevistas sin marcas de tiempo se utilizaron las preguntas como localizadores. Se registraron las fechas de entrevista mediante las cargas de los audios, realizadas el mismo día de cada sesión, y se conservaron los consentimientos como respaldo de autorización. Los requisitos derivados se justificaron mediante los procesos, estados y permisos que completan. Se integraron los cambios remotos y se regeneró el PDF para conservar tanto la nueva matriz de riesgos como el anexo actualizado.

### Resultados obtenidos

- El anexo relaciona RF01–RF15 con sus fuentes y distingue los hallazgos de entrevista del análisis funcional y sus adaptaciones.
- Las cinco entrevistas cuentan con fechas registradas y transcripciones cuya fidelidad fue confirmada durante esta revisión.
- El informe presenta una redacción formal y directa, con las referencias bibliográficas y el inventario de evidencias actualizados.
- El PDF quedó compilado y revisado visualmente, incorporando los aportes recientes del equipo.
- Los cambios del informe se publicaron en `main` mediante el commit `2024211`, asociado a los issues #8 y #10.

### Evidencias

- **Issues:** [#8 — Levantamiento y evidencias](https://github.com/Yukisan-uwo/PFC-SGRA/issues/8) y [#10 — Requisitos funcionales](https://github.com/Yukisan-uwo/PFC-SGRA/issues/10).
- **Commit:** [2024211 — Completa trazabilidad y formaliza el anexo de levantamiento](https://github.com/Yukisan-uwo/PFC-SGRA/commit/2024211).
- **Informe:** [anexo de evidencias](docs/secciones/18-evidencias.tex), [requisitos y trazabilidad](docs/secciones/06-requisitos.tex) e [informe compilado](docs/main.pdf).
- **Fuentes:** [documentación original del SGRA](evidencias/levantamiento/E1/SGRA-documentacion-original.pdf), [transcripciones](docs/secciones/19-transcripciones.tex) e [inventario del levantamiento](evidencias/levantamiento/E1/README.md).
- **Bibliografía y asistencia:** [referencias](docs/referencias/referencias.bib) y [declaración de IA](docs/secciones/16-ia.tex).

### Tiempo dedicado
40 min.

## 21 de noviembre de 2026 — Elaboración de la matriz de riesgos técnicos del SGRA (issue #25)

**Responsable:** ZAMBRANO PARRAGA LUIS MARIO.

### Actividades realizadas

- Revisé la práctica FORM-AC-01, correspondiente al análisis de la caída de Cloudflare del 21 de junio de 2022, para identificar las causas del incidente y las lecciones que podían aplicarse al SGRA.
- Analicé los problemas de configuración, propagación de cambios defectuosos y recuperación descoordinada identificados en dicha práctica.
- Elaboré una matriz con cinco riesgos técnicos relacionados con la arquitectura y las funcionalidades previstas del SGRA.
- Relacioné tres riesgos directamente con el incidente FORM-AC-01: configuración incorrecta entre servicios, propagación de cambios incompatibles y recuperación descoordinada.
- Incorporé dos riesgos adicionales: indisponibilidad del servicio académico y posibles duplicaciones de confirmaciones o notificaciones.
- Definí una escala cualitativa de probabilidad e impacto con los niveles bajo, medio y alto.
- Establecí medidas de mitigación para cada riesgo, incluyendo revisión de configuraciones, pruebas de integración, despliegues controlados, coordinación de recuperaciones y control de operaciones duplicadas.
- Relacioné el riesgo de indisponibilidad con las pruebas HTTP 503 y la recuperación del servicio académico realizadas durante E1.
- Integré el análisis en `docs/secciones/12-riesgos.tex`, compilé el informe LaTeX y revisé la presentación de la matriz en el PDF.
- Publiqué los cambios en GitHub mediante un commit relacionado con el issue #25.

### Problemas y comportamientos observados

Durante la revisión fue necesario diferenciar los fallos reales analizados en FORM-AC-01 de los riesgos que podrían presentarse en el SGRA. Aunque el proyecto no utiliza la misma infraestructura de red que Cloudflare, ambos casos permiten reconocer las consecuencias de introducir cambios incorrectos o recuperar componentes sin suficiente coordinación.

También identifiqué que algunas mitigaciones, como los despliegues escalonados y el procesamiento idempotente de notificaciones, corresponden a funcionalidades previstas para etapas posteriores y todavía no están implementadas en el esqueleto E1.

### Solución y resultados obtenidos

Se documentaron cinco riesgos técnicos con sus causas, consecuencias, valoraciones de probabilidad e impacto y medidas de mitigación.

Los riesgos R1, R2 y R3 quedaron vinculados con las lecciones de FORM-AC-01. El riesgo R4 se relacionó con las pruebas reales de comunicación entre los servicios académico y de refuerzos. El riesgo R5 retomó la posibilidad de inconsistencias entre el registro de una asignación y su notificación, identificada previamente en la práctica.

La matriz quedó incorporada en el apartado 12 del informe. La compilación permitió visualizar la tabla con sus columnas, numeración y contenido legible.

### Actividades pendientes

- Solicitar a Bryan y Khriz la revisión de las estimaciones de probabilidad e impacto.
- Confirmar que las mitigaciones propuestas sean compatibles con la arquitectura y las tecnologías previstas.
- Incorporar las observaciones que surjan de la revisión del equipo.
- Completar los criterios de aceptación del issue #25 antes de cerrarlo.

### Evidencias

- **Issue:** [#25 — Elaborar y revisar la matriz de riesgos](https://github.com/Yukisan-uwo/PFC-SGRA/issues/25).
- **Commit:** [a1d6922 — Incorporación de la matriz de cinco riesgos técnicos](https://github.com/Yukisan-uwo/PFC-SGRA/commit/a1d69227db1e8b150eec4c4ce03621892b1f50b7).
- **Matriz:** `docs/secciones/12-riesgos.tex`.
- **Informe compilado:** `docs/main.pdf`.
- **Práctica utilizada:** [FORM-AC-01 — Análisis de un fallo en un sistema distribuido real](https://github.com/Yukisan-uwo/FORM-AC-01-Analisis-de-Caso-Fallo-en-Sistema-Distribuido-Real).

### Tiempo dedicado

10 minutos.

## 21 de noviembre de 2026 — Cotejo documental y de evidencias del issue #28

**Alcance de esta entrada:** revisión técnica asistida por Codex a solicitud de Bryan. No constituye una sesión nueva ni la aprobación de los cuatro integrantes.

### Material cotejado

- ADR-001, ADR-002 y ADR-000 con las secciones 6, 8, 9, 10, 11 y 14 del informe; los C4 formales editables y sus PDF; los dos `pom.xml`, controladores y archivos `application.properties` del esqueleto E1.
- Los dos bocetos preliminares, las capturas de diseño del 20 y 21 de noviembre, la captura de reunión del 18 de noviembre, el inventario de pruebas HTTP y los enlaces del README y de esta bitácora.
- Los C4 muestran cinco perfiles, una API SGRA modular, PostgreSQL y sistemas externos. ADR-001 permanece propuesto; ADR-002 está aceptado. El código y las evidencias registran las rutas, puertos y respuestas HTTP 200, 400, 404 y 503, además de la recuperación tras reiniciar el receptor. La sección CAP/PACELC no atribuye replicación ni alta disponibilidad a E1.

### Diferencias y correcciones documentales

- ADR-000 enumeraba catálogos académicos sin expresar que, en la integración propuesta, el SGRA los consulta y el SGA simulado administra los datos de origen. Se precisó la responsabilidad y se mantuvo separado el desglose de requisitos de administración de RF13.
- ADR-000, el resumen del apartado 11 y una nota del README identificaban Spring Boot 4.0.10 solo para el receptor. Los dos POM fijan esa versión. Se distinguió la base inicialmente prevista para la API SGRA (4.0.3) de los dos servicios E1 implementados (4.0.10).
- El C4 editable de contenedores indicaba por error 4.0.10 para la API SGRA, mientras su figura PDF indicaba 4.0.3. Ambos quedaron alineados en 4.0.3 para la base inicial. El recuadro E1 dejó de llamarse «propuesto» y muestra los dos servicios implementados con 4.0.10; se actualizaron la figura PDF y su leyenda en el informe.
- El README conservaba texto de plantilla que ponía en duda la implementación del esqueleto. Se precisó que `src/` contiene los dos servicios E1, no la API SGRA completa. Se añadió el enlace al tablero documentado previamente en esta bitácora y la URL del repositorio actual; esta última se incorporó también a la portada del informe. Ambos enlaces respondieron HTTP 200 en la comprobación de esta revisión.
- Se compiló el informe con pdfLaTeX y Biber tras instalar las dependencias TeX faltantes en un árbol temporal; no quedaron citas ni referencias sin resolver. Se revisaron visualmente la figura de contenedores y el resumen de ADR-000 en el PDF generado. No se ejecutaron pruebas nuevas de los servicios.
- Al integrar los cambios posteriores de los issues #8, #10 y #25 en `main`, se conservaron sus entradas de bitácora junto con este cotejo. El conflicto del PDF se resolvió recompilándolo a partir de todas las fuentes LaTeX y bibliográficas integradas; se revisaron el C4, el resumen de ADR y el anexo resultante.

### Pendientes para cerrar la revisión grupal

- Los cuatro integrantes deben cotejar y confirmar estos ajustes. Registrar fecha, participantes y acuerdos reales en la issue #28; la presente revisión técnica no equivale a ese acuerdo.
- Confirmar si `https://github.com/Yukisan-uwo/PFC-SGRA` será la URL única de las cuatro entregas y añadir el video grupal cuando exista. El README indica entrega E1 el 22 de noviembre, mientras la portada indica 28 de noviembre; verificar la fecha aplicable con la consigna antes de editarla.
- La reproducción desde un clon limpio por otro integrante y las mediciones PE-U1 siguen registradas como pendientes en sus issues; no son resultados de esta revisión.

### Evidencias y enlaces

- [Issue #28 — Revisar coherencia y evidencias de las sesiones](https://github.com/Yukisan-uwo/PFC-SGRA/issues/28).
- [Bocetos preliminares](docs/diagramas/preliminares/), [C4 formales editables](docs/diagramas/formales/), [captura de diseño preliminar](evidencias/sesiones%20de%20dise%C3%B1o/sesion-diseno-preliminar-20112026.png), [captura de diseño formal](evidencias/sesiones%20de%20dise%C3%B1o/sesion-diseno-formal-21112026.png) y [captura de la reunión del 18 de noviembre](evidencias/Reunion-18-11-2026.png).
- [Informe compilado](docs/main.pdf), [evidencias de integración](evidencias/Implementacion/README-integracion.md) y [tablero del proyecto](https://github.com/users/Yukisan-uwo/projects/1/views/6).

### Tiempo dedicado

50 minutos.


---


# Entrega 2 (E2) — Microservicios, API y contenedores


**Periodo:** Semana 6 — del 30 de noviembre al 6 de diciembre de 2026.


**Fecha límite de entrega:** 5 de diciembre de 2026, 23:59.


---


## 2 de diciembre de 2026 — Evolución del bosquejo al C4 formal y renumeración de los ADR


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Atendí la observación del docente sobre la sección 8: el informe mostraba las vistas C4 formales, pero no explicaba cómo se llegó a ellas desde el bosquejo grupal.
- Incorporé la subsección 8.1, «Evolución del diseño arquitectónico», con dos apartados: 8.1.1, bosquejo preliminar de contexto, y 8.1.2, bosquejo preliminar de contenedores.
- Incluí los dos bocetos del issue #35 como figuras con pie y etiqueta, y referencié en el texto tanto los bosquejos como las vistas formales que se conservan en 8.2 y 8.3.
- Diferencié lo que ya estaba en el boceto —los cinco perfiles, el límite del sistema, el SGA externo, Angular, Spring Boot y PostgreSQL— de lo que precisó la formalización: responsabilidades por perfil, un solo backend desplegable, la consulta al SGA por API sin acceso directo a sus tablas y el recuadro separado de la demostración de E1.
- Renumeré el ADR de alcance, reutilización, tecnologías y datos críticos de ADR-003 a ADR-000, y reordené la sección 11 como ADR-000, ADR-001 y ADR-002.
- Actualicé el encabezado del archivo del ADR, los enlaces de ADR-001 y ADR-002, la descripción del README y las menciones de esta bitácora. Dejé libre el número ADR-003 para la futura decisión de descomposición en servicios.
- Añadí la ruta de `docs/diagramas/preliminares/` al `\graphicspath` de `main.tex` para incluir los bocetos sin duplicar archivos.
- Recompilé el informe con pdfLaTeX y Biber y revisé visualmente las páginas de la sección 8 y de la sección 11.


### Problemas y comportamientos observados


La sección 8 describía únicamente las figuras formales, de modo que el lector no podía identificar el punto de partida ni qué se había conservado y qué se había precisado. Los bocetos están exportados en modo oscuro y con etiquetas pequeñas; el de contexto, al ser casi cuadrado, no cabía después del texto y dejaba una página con espacio sin usar. Además, el ADR de alcance conservaba el número 003 en su encabezado interno, en el README, en esta bitácora y en los enlaces de ADR-001 y ADR-002.


### Solución y recuperación


Redacté 8.1 distinguiendo explícitamente lo conservado y lo precisado, y enlacé cada bosquejo con su vista formal. Ajusté el tamaño de las figuras y los saltos de página para que cada vista quedara completa y sin páginas vacías intermedias. Corregí también la redacción de apertura y presenté la consulta al SGA como una representación del diseño propuesto. Para la renumeración, actualicé el encabezado del ADR, los enlaces relativos de ADR-001 y ADR-002, el README y todas las menciones de la bitácora, y reordené los resúmenes de la sección 11.


### Resultados obtenidos


- La sección 8 explica la evolución del bosquejo al C4 formal y permite comparar las Figuras 1 y 2 con las Figuras 3 y 4.
- La sección 11 queda ordenada como ADR-000 (alcance), ADR-001 (estilo) y ADR-002 (comunicación), sin referencias residuales al anterior ADR-003.
- El ADR-003 queda disponible para la decisión de descomposición en servicios prevista en la rúbrica de E2.
- El informe recompilado tiene 71 páginas y no presenta citas ni referencias sin resolver.


### Evidencias


- **Informe:** [sección 8](docs/secciones/08-arquitectura.tex), [sección 11](docs/secciones/11-adr.tex) e [informe compilado](docs/main.pdf).
- **Bocetos:** [C4 nivel 1 — Contexto](docs/diagramas/preliminares/c4-nivel-1-contexto-preliminar.drawio.png) y [C4 nivel 2 — Contenedores](docs/diagramas/preliminares/c4-nivel-2-contenedores-preliminar.drawio.png).
- **Registro renumerado:** [ADR-000](docs/adr/ADR-000-alcance-reutilizacion-tecnologias.md).
- **Issues relacionados:** [#35 — Boceto preliminar de C4](https://github.com/Yukisan-uwo/PFC-SGRA/issues/35) y [#15 — Diagramas C4 formales](https://github.com/Yukisan-uwo/PFC-SGRA/issues/15).
- **Verificación:** compilación con pdfLaTeX y Biber y revisión visual de las páginas modificadas.


### Tiempo dedicado


1 hora


## 2 de diciembre de 2026 — Reorganización de la planificación y distribución del trabajo de E2 (issue #92)


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisión de la rúbrica de E2 y de la retroalimentación recibida en E1.
- Reorganización de los issues preliminares del tablero de GitHub Projects.
- Actualización de las descripciones, responsabilidades, dependencias, fechas objetivo y criterios de cierre.
- Organización del trabajo en cinco bloques: gestión, levantamiento actual, entregables de la rúbrica, evidencias de autoría e integración y cierre.
- Incorporación del levantamiento actual mediante encuestas a estudiantes y entrevistas a docentes, junto con la validación de requisitos y actualización documental.
- Distribución de las correcciones iniciales de E1 entre Bryan, Khriz y Mario, considerando sus roles oficiales.
- Incorporación de actividades para la revisión integral, la reproducibilidad, las evidencias obligatorias y las correcciones derivadas de retroalimentación adicional.


### Problemas y comportamientos observados


Aspectos que puedes explicar con tus propias palabras:


- La planificación preliminar no contemplaba suficientemente las correcciones de E1 ni el levantamiento actual.
- Algunas actividades necesitaban agruparse para evitar una división excesiva del trabajo.
- Era necesario establecer actividades individuales que pudieran iniciarse sin depender de la aprobación de la nueva arquitectura.


### Solución y recuperación


Explicar cómo reorganizaste los issues principales y subissues, delimitaste las responsabilidades individuales y estableciste las dependencias entre actividades, manteniendo la correspondencia con los dieciséis entregables de la rúbrica.


### Resultados obtenidos


- Planificación de E2 reorganizada en GitHub Projects.
- Incorporación del bloque de levantamiento actual y validación de requisitos.
- Distribución individual de las revisiones y correcciones iniciales de E1.
- Incorporación de actividades de evidencias, calidad, integración y retroalimentación.
- Fechas objetivo establecidas considerando el cierre del 5 de diciembre a las 23:59.


### Evidencias


- **Issue:** [#92 — Revisar y establecer la distribución del trabajo](https://github.com/Yukisan-uwo/PFC-SGRA/issues/92).
- **Tablero:** [PFC-SGRA | Aplicaciones Distribuidas](https://github.com/users/Yukisan-uwo/projects/1/views/6).
- **Planificación general:** [#36 — Organizar y mantener la planificación de E2](https://github.com/Yukisan-uwo/PFC-SGRA/issues/36).


### Tiempo dedicado


2 horas.




## 2 de diciembre de 2026 — Verificación independiente del esqueleto E1 (issue #100)


**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.


### Actividades realizadas


- Clonación del repositorio en un directorio independiente.
- Ejecución de los servicios académico y de refuerzos.
- Verificación de la comunicación REST y las respuestas HTTP.
- Comprobación de la caída y recuperación del servicio académico.
- Registro de evidencias y actualización del apartado correspondiente en LaTeX.


### Problemas y comportamientos observados


El comando `java -version` mostró Java 25.0.1, mientras que los servicios iniciaron con Java 21.0.9. También se identificaron limitaciones relacionadas con la configuración local de los servicios, la falta de persistencia y autenticación.


### Solución y recuperación


Se comprobó mediante Maven Wrapper que el JDK utilizado correspondía a Java 21. Se detuvo y reinició el servicio académico para verificar el comportamiento del servicio de refuerzos ante la indisponibilidad de su dependencia.


### Resultados obtenidos


- Siete escenarios de prueba conformes.
- Recuperación de la comunicación sin reiniciar el servicio de refuerzos.
- Ocho capturas de evidencia.
- Registro de las limitaciones técnicas que deberán atenderse durante E2.
- Actualización del informe y del registro técnico de verificación.


### Evidencias


- **Issue:** [#100](https://github.com/Yukisan-uwo/PFC-SGRA/issues/100).
- **Commit:** [4ce1d49](https://github.com/Yukisan-uwo/PFC-SGRA/commit/4ce1d49dbe1a7eec30672ef754e59b192c56980b).
- **Pruebas:** [Verificación inicial](evidencias/E2/verificacion-inicial/).
- **Documentación:** [Esqueleto funcional](docs/secciones/14-esqueleto.tex).


### Tiempo dedicado


2 horas.


## 2 de diciembre de 2026 — Organización de la estructura documental y convenciones de colaboración de E2 (issues #93 y #94)


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisión de la estructura LaTeX de E1, los avances recientes del equipo y los entregables solicitados en la rúbrica de E2.
- Reorganización del archivo `docs/main.tex` para incorporar los nuevos apartados del documento acumulativo, conservando las secciones y evidencias históricas.
- Creación de las plantillas correspondientes al registro de cambios, API Gateway, contrato REST, seguridad, contenerización, resiliencia y matriz de trazabilidad.
- Organización de archivos independientes dentro de `docs/secciones/e2/` para distribuir los contenidos compartidos entre sus respectivos autores.
- Incorporación de los anexos destinados al levantamiento actual y a las evidencias de diseño y ejecución de E2.
- Actualización de `13-plan.tex` con la planificación de E2, la distribución de responsabilidades documentales, la organización de archivos compartidos y los criterios de verificación de la entrega.
- Preparación de los apartados destinados a las convenciones de colaboración, control de versiones, autoría y protección de evidencias.
- Publicación de la estructura documental y del PDF actualizado en el repositorio.


### Problemas y comportamientos observados


La estructura de E1 no contemplaba todos los apartados solicitados en E2. Además, varias secciones requerían aportes de diferentes integrantes, lo que podía generar conflictos durante la integración de los archivos LaTeX.


### Solución y recuperación


Se conservaron los nombres de los archivos existentes y se incorporaron nuevas secciones con el prefijo `e2-`. Los apartados compartidos se dividieron en archivos independientes por autor y se integraron mediante la estructura del documento principal.


Se centralizó en el apartado de planificación la distribución de archivos y sus responsables para facilitar la coordinación del equipo.


### Resultados obtenidos


- Estructura documental acumulativa preparada para los dieciséis entregables de E2.
- Archivos individuales organizados según las responsabilidades de cada integrante.
- Secciones históricas de E1 conservadas.
- Distribución documental y responsabilidades sobre archivos compartidos incorporadas al informe.
- Criterios de integración y verificación de E2 documentados.
- Cambios publicados en GitHub y cierre de los issues #93 y #94.
- Queda pendiente completar y acordar las convenciones de colaboración y autoría señaladas en el apartado de planificación.


### Evidencias


- **Issues:** [#93 — Preparar la estructura del documento LaTeX acumulativo](https://github.com/Yukisan-uwo/PFC-SGRA/issues/93) y [#94 — Establecer las convenciones de colaboración y autoría](https://github.com/Yukisan-uwo/PFC-SGRA/issues/94).
- **Commit:** [a617022 — Organice la estructura documental y las convenciones de E2](https://github.com/Yukisan-uwo/PFC-SGRA/commit/a6170227b2a93a6391e81cbe64086e00cb625a5f).
- **Archivos principales:** `docs/main.tex`, `docs/secciones/`, `docs/secciones/e2/` y `docs/main.pdf`.

### Tiempo dedicado


1 hora.


## 2 de diciembre de 2026 — Integración de cambios de E2 y registro de cambios de Bryan (R02.1)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Actualicé el repositorio local con los cambios publicados en `origin/main` mediante integración fast-forward, desde `b768274` hasta `a617022`.
- Revisé los apartados nuevos de E2: registro de cambios, API Gateway, OpenAPI, seguridad, contenerización, resiliencia, trazabilidad y los marcadores de los ADR-003, ADR-004 y ADR-005.
- Comprobé que la sección de evolución del diseño conservara sus referencias y su numeración automática tras el reordenamiento del documento, y que el registro de alcance siguiera identificado como ADR-000.
- Corregí la redacción de apertura de la sección de arquitectura, que había quedado como «durante la actividad diseño».
- Registré en `docs/secciones/e2/cambios-bryan.tex` cuatro filas con la situación anterior, la observación o evidencia, el cambio realizado y el ADR o análisis que lo respalda.
- Ajusté la columna de ADR de la tabla para que el texto del análisis CAP/PACELC no desbordara el margen.
- Recompilé el informe con pdfLaTeX y Biber y revisé visualmente la tabla del registro de cambios.


### Problemas y comportamientos observados


Los cambios del equipo llegaron con marcadores pendientes asignados a varios integrantes y con una sección nueva al inicio del documento, lo que desplazó la numeración de arquitectura y de los ADR. En la tabla, el rótulo «Ajuste del análisis CAP/PACELC» excedía el ancho de la columna de ADR y provocaba un desbordamiento de 13 pt. La tabla general conserva además un desbordamiento mínimo previo de 1,85 pt en la alineación de columnas.


### Solución y recuperación


Verifiqué que la numeración desplazada no rompiera las referencias internas del informe ni los enlaces entre figuras. Sustituí el rótulo largo por un salto de línea explícito y un punto de corte después de la barra, de modo que el texto se distribuya en dos líneas sin invadir la columna vecina. El desbordamiento mínimo de la tabla no proviene de esta entrada y no afecta la lectura.


### Resultados obtenidos


- El registro de cambios incluye cuatro filas propias: la evolución del bosquejo al C4 formal, la renumeración del ADR de alcance, y las dos precisiones del análisis CAP/PACELC sobre reservas y recursos.
- Las filas distinguen lo documentado de lo implementado y no atribuyen pruebas ni resultados que no se hayan ejecutado.
- El informe recompilado tiene 87 páginas y no presenta errores de compilación ni referencias sin resolver.
- Los marcadores pendientes de los demás integrantes se conservaron intactos.
- Los cambios se registraron en el commit `97e8bd4` y se integraron con los del equipo antes de publicarlos.


### Evidencias


- **Archivos modificados:** `docs/secciones/e2/cambios-bryan.tex`, `docs/secciones/08-arquitectura.tex`, `docs/secciones/10-cap-pacelc.tex` y `docs/main.pdf`.
- **Cambios integrados:** [commit a617022](https://github.com/Yukisan-uwo/PFC-SGRA/commit/a617022).
- **Registro de cambios:** [e2/cambios-bryan.tex](docs/secciones/e2/cambios-bryan.tex) y [tabla del apartado 2](docs/secciones/e2-registro-cambios.tex).
- **Rúbrica de referencia:** `Rubrica E2.md`, entregable 2.
- **Verificación:** compilación con pdfLaTeX y Biber y revisión visual de la tabla en el PDF.


### Tiempo dedicado


1 hora.


## 3 de diciembre de 2026 — Registro de cambios de E1 y revisión del entorno Docker (issue #40)


**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.


### Actividades realizadas


- Actualización del repositorio local.
- Revisión de las correcciones realizadas por los integrantes.
- Registro de tres modificaciones correspondientes a la verificación independiente de E1.
- Identificación de los ADR relacionados con los cambios.
- Compilación y revisión visual del informe.
- Comprobación de las versiones de Docker Engine y Docker Compose.


### Problemas y comportamientos observados


Inicialmente Docker no estableció conexión con el motor de ejecución. Además, la configuración definitiva de los contenedores depende de la arquitectura de microservicios que se encuentra desarrollando el responsable de arquitectura.


### Solución y recuperación


Se inició el motor de Docker y se comprobó nuevamente su disponibilidad. Se decidió esperar la definición de los microservicios antes de construir las imágenes definitivas.


### Resultados obtenidos


- Registro individual de cambios incorporado al informe.
- Compilación correcta del documento LaTeX.
- Docker Engine 29.9.3 y Docker Compose v5.7.1 disponibles.
- Referencia al ADR-005 pendiente de actualizar después de su elaboración.


### Evidencias


- **Issue:** [#40](https://github.com/Yukisan-uwo/PFC-SGRA/issues/40).
- **Documentación:** [Registro individual de cambios](docs/secciones/e2/cambios-mario.tex).


### Tiempo dedicado


30 minutos.


## 3 de diciembre de 2026 — Descomposición en microservicios y propiedad de datos (issues #101, #103 y #74)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Revisé los requisitos RF01–RF15 y RNF01–RNF06, el ADR-000 de alcance, el ADR-001 de estilo arquitectónico, el ADR-002 de comunicación y el análisis CAP/PACELC para contrastar la descomposición con las decisiones ya registradas.
- Identifiqué las capacidades del negocio y las agrupé por cohesión de reglas: solicitudes, programación y participación, ejecución e historial, espacios físicos, seguimiento académico, identidad y acceso, administración y configuración, y notificaciones.
- Redacté la subsección 9.4 «Descomposición en microservicios», con las subsecciones de capacidades y límites, alternativas y justificación, catálogo de los cinco servicios, y riesgos y verificación.
- Comparé cuatro alternativas de descomposición (tres, cuatro, cinco y ocho servicios) según cohesión, autonomía de despliegue, consistencia de estados, costo de comunicación y capacidad operativa del equipo.
- Documenté el catálogo de MS01 Refuerzos, MS02 Espacios, MS03 Identidad, MS04 Notificaciones y MS05 Integración Académica, con sus requisitos, responsabilidades, límites e interacciones.
- Redacté la subsección 9.6 «Propiedad de datos», con una matriz de datos propios y accesos por contrato, y precisé la asignación entre Refuerzos y Espacios y la notificación de cambios confirmados.
- Incorporé el patrón Cache-Aside como medida propuesta para reducir consultas repetidas al SGA, aclarando que no sustituye la verificación de vigencia en operaciones críticas y que su efecto aún debe medirse.
- Agregué las referencias de Abgaz et al. para el enfoque de descomposición, Kazanavičius et al. para la propiedad de datos y Microsoft Learn para Cache-Aside.
- Redacté el ADR-003 «Descomposición del SGRA en microservicios» en estado Propuesto, con contexto, alternativas, decisión propuesta y consecuencias, y actualicé su resumen en el informe.
- Recompilé el informe con pdfLaTeX y Biber y revisé la tabla de contenido y las tablas nuevas.


### Problemas y comportamientos observados


La documentación de E1 describe un backend modular y una demostración de dos procesos, mientras que E2 requiere una arquitectura de microservicios. Era necesario distinguir lo implementado de lo propuesto para no atribuir a la demostración E1 resultados que no se verificaron. Además, el contrato del SGA simulado no confirma todavía si ofrece el catálogo y la ocupación institucional de aulas y laboratorios, dato del que depende parte de la validación de reservas. La subsección 9.5, correspondiente al C4 de nivel 3, sigue pendiente y no puede cerrarse hasta la revisión de diseño del equipo.


### Solución y recuperación


Mantuve la propuesta en estado Propuesto y redacté el texto en condicional donde la decisión aún no está acordada. Separé explícitamente los datos institucionales, cuyo propietario es el SGA, de los datos operativos del SGRA. Para las operaciones de reserva, distinguí el estado del refuerzo (MS01) del estado de la asignación (MS02) y dejé constancia de que la ocupación conocida no garantiza exclusión frente a escrituras externas que el contrato no coordine. Donde el borrador atribuía resultados a la caché, lo reformulé como una medida a evaluar bajo las condiciones de RNF01 y RNF02.


### Resultados obtenidos


- La sección 9.4 justifica la descomposición en cinco servicios y descarta explícitamente la separación excesiva de ocho servicios.
- La sección 9.6 define la propiedad de datos por servicio y evita accesos directos entre bases.
- El ADR-003 queda registrado en estado Propuesto, con sus alternativas y consecuencias, pendiente de revisión del equipo.
- El informe recompilado tiene 93 páginas, sin referencias sin resolver.
- El C4 de nivel 3 permanece pendiente y no se presentó como completado.


### Evidencias


- **Issues:** [#101](https://github.com/Yukisan-uwo/PFC-SGRA/issues/101), [#103](https://github.com/Yukisan-uwo/PFC-SGRA/issues/103) y [#74](https://github.com/Yukisan-uwo/PFC-SGRA/issues/74).
- **Documentación:** [sección 9.4 y 9.6](docs/secciones/08-arquitectura.tex), [ADR-003](docs/adr/ADR-003-descomposicion-microservicios.md), [resumen del ADR-003](docs/secciones/e2/adr-003.tex) y [referencias](docs/referencias/referencias.bib).
- **Rúbrica de referencia:** `Rubrica E2.md`, entregables 3, 4 y 12.
- **Verificación:** compilación con pdfLaTeX y Biber; 93 páginas y sin referencias sin resolver.


### Tiempo dedicado


4 horas.




## 3 de diciembre de 2026 — Reorganización de las evidencias del levantamiento


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Reorganicé las evidencias del levantamiento anterior para diferenciarlas de las obtenidas durante la segunda entrega. Trasladé los audios, consentimientos, fotografía, transcripciones, inventario e informe original a la carpeta `evidencias/levantamiento/E1/`.


- Actualicé las referencias y rutas de los archivos afectados para mantener la trazabilidad del material histórico y evitar conflictos con las nuevas evidencias del levantamiento actual.


### Resultados obtenidos


- Separación de las evidencias históricas de E1 y actuales de E2.
- Actualización de las referencias documentales y bibliográficas.
- Conservación de los 12 archivos históricos, cuyo traslado
  fue reconocido por Git con un 100 % de similitud.
- Comprobación de las rutas relativas del inventario de E1.
- Verificación mediante búsqueda de referencias antiguas
  en los archivos Markdown, LaTeX y BibTeX.


### Evidencias


- **Actividad:** Organización documental de E1 y E2.


- **Commit:** `e0f5c3f`.
- **Inventario histórico:** [Evidencias E1](evidencias/levantamiento/E1/README.md).
- **Archivos modificados:** `README.md`, `BITACORA.md`,
  `docs/referencias/referencias.bib`,
  `docs/secciones/18-evidencias.tex` y los archivos
  trasladados a `evidencias/levantamiento/E1/`.


### Tiempo dedicado


30 min.




## 3 de diciembre de 2026 — L01.1: Levantamiento actual con estudiantes


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Preparé y apliqué una encuesta mediante Microsoft Forms para identificar las necesidades, dificultades y preferencias de los estudiantes respecto a la gestión actual de los refuerzos académicos.


- El instrumento estuvo compuesto por 15 preguntas, incluyendo preguntas de selección simple, selección múltiple, valoración y respuesta abierta. Se obtuvieron 14 respuestas voluntarias durante el 3 de diciembre de 2026.


- Organicé las respuestas, retiré los correos electrónicos de los participantes de los datos destinados al repositorio y preparé los resultados descriptivos mediante frecuencias, porcentajes y gráficos.


- Durante la revisión de los resultados identifiqué la necesidad de recodificar la pregunta de satisfacción, convirtiendo las valoraciones originales de 1 a 6 estrellas en una escala de 0 a 5 puntos.


- Incorporé la metodología, los resultados, las interpretaciones, los hallazgos y las limitaciones del levantamiento en `docs/secciones/e2/contexto-estudiantes.tex`.


- Además, preparé un documento de propuestas de actualización de requisitos funcionales como insumo para la revisión y formalización correspondiente a L01.3 (#96).


### Decisiones y acuerdos


- Diferenciar el levantamiento actual del material
  histórico utilizado en E1.
- Considerar las limitaciones de una muestra voluntaria
  no probabilística de 14 participantes.
- Proponer el aprovechamiento de los horarios académicos
  proporcionados por el SGA para identificar franjas
  potencialmente disponibles, considerando las restricciones
  y preferencias establecidas por el docente.
- Mantener en discusión la posible incorporación de
  una funcionalidad de valoración o retroalimentación
  estudiantil posterior al refuerzo.
- No modificar directamente el catálogo de requisitos
  funcionales hasta completar su revisión y formalización
  en L01.3.


### Resultados obtenidos


- 14 respuestas recopiladas y anonimizadas.
- Instrumento de encuesta documentado en PDF.
- Dos archivos CSV con las respuestas anonimizadas
  y los resultados descriptivos.
- 14 gráficos estadísticos disponibles en formatos PDF y PNG.
- Dos capturas de la aplicación de la encuesta.
- 12 hallazgos estudiantiles relacionados con las
  necesidades funcionales del SGRA.
- 11 propuestas candidatas para la revisión de requisitos.


Entre los principales resultados se identificaron
dificultades para solicitar refuerzos, preferencias
respecto a la selección de horarios, interés en la
participación grupal, necesidad de alternativas ante
la imposibilidad de asistir y acceso a materiales
posteriores a las sesiones.


### Actividades pendientes


Contrastar los hallazgos estudiantiles con el levantamiento
docente y formalizar los requisitos mediante L01.3 (#96),
a cargo del responsable de calidad. Posteriormente,
completar la integración documental y los anexos del
levantamiento actual mediante L01.4 (#97).


### Evidencias


- **Issue:** [#38](https://github.com/Yukisan-uwo/PFC-SGRA/issues/38).


- **Commit:** `cb70598`.
- **Issue de origen:** [#38](https://github.com/Yukisan-uwo/PFC-SGRA/issues/38).
- **Issue destinatario:** [#96 — L01.3](https://github.com/Yukisan-uwo/PFC-SGRA/issues/96).
- **Inventario:** [Levantamiento estudiantil E2](evidencias/levantamiento/E2/estudiantes/README.md).
- **Instrumento:** [Encuesta aplicada](evidencias/levantamiento/E2/estudiantes/instrumento-encuesta.pdf).
- **Datos:** [Respuestas anonimizadas](evidencias/levantamiento/E2/estudiantes/respuestas-anonimizadas.csv).
- **Resultados:** [Resultados descriptivos](evidencias/levantamiento/E2/estudiantes/resultados-descriptivos.csv).
- **Gráficos:** [Gráficos estadísticos](evidencias/levantamiento/E2/estudiantes/graficos/).
- **Capturas:** [Evidencias de aplicación](evidencias/levantamiento/E2/estudiantes/capturas/).
- **Propuesta:** [Cambios candidatos de requisitos](evidencias/levantamiento/E2/estudiantes/propuesta-cambios-requisitos.md).
- **Documentación:** `docs/secciones/e2/contexto-estudiantes.tex`
  y `docs/main.pdf`.



### Tiempo dedicado


2 horas.




## 3 de diciembre de 2026 — R01: Actualización de la portada del informe


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Actualicé la portada del informe acumulativo para identificar la segunda entrega del Proyecto Fin de Curso, correspondiente a la versión 2.0 del SGRA.


- Modifiqué las macros compartidas de identificación para diferenciar las fechas, versiones y títulos de E1 y E2, conservando la identificación histórica de la primera entrega.


### Resultados obtenidos


- Actualización de la identificación del informe a E2,
  versión 2.0.
- Actualización de la fecha de entrega al 5 de diciembre
  de 2026.
- Conservación de los datos institucionales y la URL
  completa del repositorio.
- Se mantienen los integrantes y roles oficiales de E1,
  debido a que no se han acordado modificaciones.
- Conservación de la identificación histórica de la
  carátula de E1.
- Regeneración del informe acumulativo.


### Evidencias


- **Issue:** [#39](https://github.com/Yukisan-uwo/PFC-SGRA/issues/39).


- **Commit:** [`83a2454`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/83a24546415a3db92fe88828c9f43474068cc561).
- **Archivos modificados:** `docs/datos-portada.tex`,
  `docs/portada.tex`, `docs/caratula-e1.tex`
  y `docs/main.pdf`.
- **Informe actualizado:** [main.pdf](docs/main.pdf).


### Tiempo dedicado


30 min.




## 3 de diciembre de 2026 — R05.1: Estructura y convenciones del contrato OpenAPI


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisé la descomposición del SGRA en cinco microservicios documentada en el ADR-003 como referencia para establecer la organización del contrato REST.


- Definí las convenciones iniciales de nomenclatura de recursos, versionado, métodos HTTP, parámetros, filtros, paginación, identificadores de operaciones, seguridad y manejo de errores.


- Opté por una estructura modular del contrato OpenAPI para facilitar el trabajo simultáneo de los integrantes y reducir los conflictos de integración.


- Preparé los archivos iniciales por dominio, los componentes comunes y la guía de convenciones para los responsables de incorporar las operaciones REST.


### Decisiones y acuerdos


- OpenAPI 3.0.3 y versión 1.0.0 del contrato.
- Ruta base externa `/api/v1`.
- Recursos en español, plural y `kebab-case`.
- Campos JSON e identificadores de operaciones en `camelCase`.
- Operaciones específicas para transiciones complejas de estado.
- Paginación con índice inicial cero.
- Manejo uniforme de errores mediante RFC 9457.
- Autenticación JWT Bearer por defecto para la API externa.
- Extensiones OpenAPI para la trazabilidad de requisitos,
  microservicios y estado de implementación.
- Separación entre contratos REST externos e internos.
- Consolidación automática mediante Redocly CLI 2.87.0.


### Validaciones


Utilicé Node.js 26.13.1, NPM 11.20.0 y Redocly CLI 2.87.0
para comprobar la estructura inicial del contrato.


| Comprobación | Tiempo | Resultado |
| --- | --- | --- |
| Validación de `openapi-root.yaml` | 31 ms | Válido |
| Consolidación de `openapi.yaml` | 16 ms | Correcto |
| Validación de `openapi.yaml` | 19 ms | Válido |


Las validaciones se realizaron mediante el conjunto de
reglas `spec`. Se comprobó la estructura inicial y la
resolución de las referencias existentes.


Estas comprobaciones no constituyen la validación definitiva
del contrato completo ni de su concordancia con la
implementación, actividades correspondientes a R05.6 (#106).


### Actividades pendientes


Construir los esquemas y componentes reutilizables
del contrato mediante R05.2 (#48), en coordinación
con los responsables de arquitectura y desarrollo.


### Evidencias


- **Issue:** [#47](https://github.com/Yukisan-uwo/PFC-SGRA/issues/47).


- **Commit:** [`2286a5e`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/2286a5e13731f63ca6c92c63e2671064a046a2d0).
- **Contrato modular:** [openapi-root.yaml](api/openapi-root.yaml).
- **Contrato consolidado:** [openapi.yaml](api/openapi.yaml).
- **Convenciones:** [README del API](api/README.md).
- **Componentes iniciales:** [components/](api/components/).
- **Operaciones por dominio:** [paths/](api/paths/).
- **Contratos internos:** [internal/](api/internal/).
- **Documentación:** `docs/secciones/e2/openapi-diseno.tex`.
- **Informe:** [main.pdf](docs/main.pdf).

### Tiempo dedicado


1 hora 30 min.




## 3 de diciembre de 2026 — Contenerización inicial e integración de servicios (issues #61, #62 y #107)


**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.


### Actividades realizadas


- Construcción de Dockerfiles multi-stage para los servicios académico y de refuerzos.
- Configuración de archivos `.dockerignore`.
- Construcción y ejecución de las imágenes Docker.
- Externalización de la dirección del servicio académico.
- Configuración inicial de Docker Compose y su red interna.
- Pruebas de comunicación, indisponibilidad y recuperación.
- Actualización del apartado de contenerización del informe.


### Problemas y comportamientos observados


Durante las primeras pruebas, el servicio de refuerzos devolvió HTTP 503 porque utilizaba una dirección localhost para consultar al servicio académico desde otro contenedor.


### Solución y recuperación


Se externalizó la dirección del receptor mediante la variable `SGRA_ACADEMICO_URL` y se configuró la comunicación utilizando el nombre del servicio dentro de la red Docker.
Posteriormente, se detuvo y reinició el servicio académico para comprobar la recuperación de la comunicación.


### Resultados obtenidos


- Dos imágenes Docker construidas y ejecutadas correctamente.
- Comunicación REST mediante la red interna de Docker Compose.
- Respuestas HTTP 200, 400 y 404 conformes.
- Respuesta HTTP 503 ante la detención del receptor.
- Recuperación mediante HTTP 200 sin reiniciar refuerzos.
- Siete capturas de evidencia.
- Documentación técnica actualizada.


### Evidencias


- **Commit:** [755439f](https://github.com/Yukisan-uwo/PFC-SGRA/commit/755439fdaf433f49da2481bb805a42599995310f).
- **Configuración:** [docker-compose.yml](docker-compose.yml).
- **Capturas:** [Contenerización](evidencias/E2/contenerizacion/).
- **Documentación:** [Estrategia de contenerización](docs/secciones/e2-contenerizacion.tex).
- **Issues:** #61, #62 y #107.


### Tiempo dedicado


3 horas.


## 3 de diciembre de 2026 — Propiedad de datos e interacciones entre microservicios (issues #103 y #101)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Amplié la sección 9.6 con la evolución del modelo de datos original, la comparación de alternativas de persistencia y las matrices de propiedad e interacciones. Propuse cinco bases privadas en una instancia PostgreSQL para desarrollo y pruebas.
- Documenté el control de reservas concurrentes, la recuperación de resultados pendientes y el tratamiento de confirmaciones tardías mediante la versión de programación. Incorporé escenarios de verificación para reservas, avisos, archivos, auditoría y restauración.
- Actualicé el catálogo de MS04 en la sección 9.4 para indicar que la contraseña SMTP, modificable desde el panel administrativo, se almacena cifrada con AES-256-GCM y que la clave se suministra como secreto externo.
- Incorporé dos guías de Microsoft Learn para respaldar la persistencia privada por servicio y el patrón Transactional Outbox.


### Problemas y comportamientos observados


El catálogo de MS04 describía las credenciales del proveedor como secretos externos, mientras que el diseño de RF13.5 prevé actualizar la contraseña SMTP desde el panel administrativo. Además, sigue pendiente confirmar si el contrato del SGA simulado permite consultar la ocupación institucional de los espacios.


### Solución y recuperación


Unifiqué ambos apartados: MS04 conserva la contraseña cifrada y recibe la clave por separado. También distinguí el control de concurrencia de las reservas del SGRA de la consulta de ocupación institucional. Cuando esta consulta sea necesaria y no pueda verificarse, MS02 no confirma la asignación.


### Resultados obtenidos


- La sección 9.6 identifica los propietarios, las referencias entre dominios y el comportamiento esperado ante fallos parciales. La topología se documentó como propuesta y los escenarios como verificaciones previstas.
- El informe se recompiló con pdfLaTeX y Biber: 108 páginas, sin referencias sin resolver.


### Evidencias


- **Issues:** [#103](https://github.com/Yukisan-uwo/PFC-SGRA/issues/103) y [#101](https://github.com/Yukisan-uwo/PFC-SGRA/issues/101).
- **Documentación:** [Secciones 9.4 y 9.6](docs/secciones/08-arquitectura.tex), [referencias](docs/referencias/referencias.bib) e [informe compilado](docs/main.pdf).


### Tiempo dedicado


4 horas.


## 2 y 3 de diciembre de 2026 — Sesiones de diseño de la descomposición en microservicios (issues #102, #74 y #88)


**Integrantes participantes:** Bryan Lombeida, Khriz Coronel, Belinda Toaquiza y Mario Zambrano.


### Actividades realizadas


- El 2 de diciembre se realizó una sesión virtual para discutir el bosquejo inicial de la descomposición. En esa versión se representaron el frontend Angular, el API Gateway con JWT y los servicios MS01, MS02 y MS03.
- El 3 de diciembre se revisó el bosquejo hecho a mano y se completó la propuesta con MS04, MS05, las bases privadas por servicio y la relación entre REST y RabbitMQ.
- Se acordó mantener unidos los servicios que comparten el ciclo de vida del refuerzo y separar Espacios, Identidad, Notificaciones e Integración Académica.
- Se acordó que Angular y el API Gateway son componentes de acceso y presentación, no microservicios de negocio.
- Se conservaron las capturas de ambas sesiones y el bosquejo original en `evidencias/sesiones de diseño/E2/`.


### Problemas y comportamientos observados


El primer bosquejo solo cubría tres servicios y no mostraba las bases de datos ni el mecanismo de mensajería. Durante la segunda sesión se completó la vista y se precisó que cada servicio tendría su propia base PostgreSQL, aunque para desarrollo y pruebas las cinco compartieran una instancia.


### Solución y recuperación


Se completó el bosquejo a mano con los cinco servicios, sus bases y las rutas principales del Gateway. Las capturas conservan la fecha y los nombres de los participantes visibles en la interfaz; no se modificaron para cambiar su contenido.


### Resultados obtenidos


- Quedó definida la descomposición en cinco microservicios que se documenta en el ADR-003.
- Las evidencias de las sesiones se incorporaron a la sección de diseño del informe.
- La propuesta fue confirmada por el equipo y el ADR-003 pasó a estado Aceptado.


### Evidencias


- `evidencias/sesiones de diseño/E2/bosquejo-discusion.png`, sesión del 2 de diciembre de 2026.
- `evidencias/sesiones de diseño/E2/bosquejo-final.png`, sesión del 3 de diciembre de 2026.
- `evidencias/sesiones de diseño/E2/bosquejo-mano.png`, bosquejo original.
- `docs/secciones/e2/evidencias-diseno.tex`.


### Tiempo dedicado


Por confirmar por los integrantes.


## 4 de diciembre de 2026 — Persistencia, healthchecks y ADR-005 (issues #62, #107 y #108)


**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.


### Actividades realizadas


- Configuración de PostgreSQL 17 siguiendo el patrón Database per Service.
- Creación de cinco bases privadas con usuarios independientes.
- Configuración de variables de entorno y permisos de conexión.
- Pruebas de aislamiento y persistencia del volumen.
- Incorporación de Spring Boot Actuator.
- Configuración de healthchecks y dependencias de arranque.
- Elaboración del ADR-005.
- Actualización del informe y del registro individual de cambios.


### Problemas y comportamientos observados


La utilización de una instancia PostgreSQL compartida requiere restringir los permisos de cada usuario para evitar el acceso directo a bases de otros servicios.
La instancia también representa un punto común de fallo para los microservicios.


### Solución y recuperación


Se configuraron permisos independientes mediante un script SQL de inicialización. Se incorporó un volumen persistente y comprobaciones de salud para PostgreSQL y las aplicaciones Java.
Se recreó el contenedor PostgreSQL para verificar la conservación de los registros de prueba.


### Resultados obtenidos


- Cinco bases privadas creadas.
- 25 privilegios de conexión conformes.
- Acceso a una base ajena rechazado.
- Dos registros recuperados después de recrear PostgreSQL.
- Tres contenedores en estado healthy.
- Siete capturas adicionales.
- ADR-005 documentado.


La integración JDBC y el Gateway permanecen pendientes.


### Evidencias


- **Commit:** [5c1e38d](https://github.com/Yukisan-uwo/PFC-SGRA/commit/5c1e38d47a4442ce614c5c59bc8f3517d230e59f).
- **Capturas:** [Contenerización](evidencias/E2/contenerizacion/).
- **ADR:** [ADR-005](docs/adr/ADR-005-contenerizacion.md).
- **Issues:** #62, #107, #108 y #40.


### Tiempo dedicado


4 horas.




## 4 de diciembre de 2026 — Políticas de resiliencia y actualización de riesgos (issues #64 y #72)


**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.


### Actividades realizadas


- Revisión de las interacciones entre microservicios y los requisitos no funcionales.
- Definición de políticas de timeout, reintentos y circuit breaker.
- Actualización de la matriz de riesgos técnicos respecto de E1.
- Incorporación de prioridades, responsables, medidas de mitigación y mecanismos de comprobación.
- Actualización y compilación del informe.


### Problemas y comportamientos observados


La distribución del SGRA introduce nuevas dependencias que pueden afectar la disponibilidad y la integridad de los datos. Los reintentos sin control también pueden generar sobrecarga o duplicar operaciones.


### Solución propuesta


Se establecieron límites de espera por llamada, reintentos controlados para consultas seguras y condiciones de apertura y recuperación del circuit breaker.
Se ampliaron los riesgos considerando la arquitectura de microservicios, el Gateway, la persistencia y la contenerización.


### Resultados obtenidos


- Matriz de políticas para diez grupos de interacciones.
- Doce riesgos técnicos identificados.
- Diez riesgos de prioridad alta y dos de prioridad media.
- Medidas de mitigación y comprobación documentadas.
- Diferenciación entre las medidas propuestas y las verificadas experimentalmente.


### Evidencias


- **Commit:** [1f13773](https://github.com/Yukisan-uwo/PFC-SGRA/commit/1f1377321d3fb88069abe32dbd7dbeae59b91e81).
- **Resiliencia:** [e2-resiliencia.tex](docs/secciones/e2-resiliencia.tex).
- **Riesgos:** [12-riesgos.tex](docs/secciones/12-riesgos.tex).
- **Issues:** #64 y #72.


### Tiempo dedicado


1 hora.




## 4 de diciembre de 2026 — Validación preliminar de requisitos (issue #96)


**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.


### Actividades realizadas


- Revisión del levantamiento estudiantil realizado durante E2.
- Comprobación de los resultados mediante las respuestas anonimizadas.
- Contraste de los hallazgos con los requisitos existentes.
- Análisis de las once propuestas de modificación y ampliación.
- Actualización y compilación del informe.


### Problemas y comportamientos observados


Varias propuestas estudiantiles requieren modificar las reglas de programación y participación en sesiones grupales. Sin embargo, todavía falta contrastarlas con las necesidades y restricciones identificadas por los docentes.


### Resultados obtenidos


- Verificación de las 14 respuestas recopiladas.
- Ocho participantes respaldan el retiro individual.
- Siete participantes respaldan la incorporación a refuerzos grupales existentes.
- Once propuestas evaluadas preliminarmente.
- Identificación de requisitos respaldados y limitaciones del levantamiento.


Se conserva el catálogo vigente hasta completar la validación conjunta.


### Evidencias


- **Commit:** [a04ed7c](https://github.com/Yukisan-uwo/PFC-SGRA/commit/a04ed7c7d4777acc8e0e63daecc879ba6bf6f801).
- **Documentación:** [Validación de requisitos](docs/secciones/e2/validacion-requisitos.tex).
- **Captura:** [Verificación de resultados](evidencias/levantamiento/E2/validacion/).
- **Issue:** #96.


### Tiempo dedicado


1 hora.


## 4 de diciembre de 2026 — Entrevistas docentes y restricciones del dominio (issue #95)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Realicé dos entrevistas semiestructuradas a docentes. La primera (D01) se centró en la gestión de solicitudes, horarios, espacios y registro de sesiones; la segunda (D02) exploró expectativas de agilidad, disponibilidad, usabilidad y acceso desde distintos dispositivos.
- Integré las 13 preguntas principales, los datos generales de las entrevistas y la matriz de hallazgos en el apartado «Instrumentos y registros de entrevistas» del informe de E2.
- Contrasté las respuestas con los requisitos funcionales, RNF01–RNF04 y las responsabilidades de los cinco microservicios. Dejé como propuestas de refinamiento la detección de solicitudes duplicadas, la agenda y los recordatorios anticipados.


### Problemas y comportamientos observados


D01 estimó el tiempo de gestión manual por solicitud, mientras que D02 describió la duración de actividades pedagógicas sin cuantificar el tiempo de trámite. El registro de D02 se basa en una transcripción automática sintetizada. La recepción de su consentimiento y la autorización del audio siguen pendientes de verificar.


### Solución y recuperación


Separé los dos tipos de tiempos y vinculé los hallazgos con los códigos de participante y pregunta. Presenté las expectativas de D02 como evidencia cualitativa y conservé los criterios vigentes de los RNF. Documenté la limitación del registro de D02 y el respaldo que exige el issue #95: consentimiento y acta firmada o audio autorizado.


### Resultados obtenidos


- Quedó documentada la estimación de D01: 20–30 minutos para una solicitud habitual y 45 minutos o más con reprogramación o coordinación compleja. Es una referencia exploratoria del proceso manual.
- Los hallazgos son compatibles con la distribución de responsabilidades propuesta para E2 y no justifican por sí solos modificar los límites de los servicios.
- Verifiqué la compilación con pdfLaTeX y Biber en un directorio temporal: 120 páginas, sin referencias sin resolver.


### Evidencias


- **Issue:** [#95 — Entrevistas a docentes y restricciones del dominio](https://github.com/Yukisan-uwo/PFC-SGRA/issues/95).
- **Documentación:** [Levantamiento de E2](docs/secciones/e2-levantamiento.tex), [guía de entrevistas](evidencias/levantamiento/E2/docentes/guia-entrevista.md) y [análisis de resultados](evidencias/levantamiento/E2/docentes/analisis-resultados.md).


### Tiempo dedicado


1 hora y media.


## 4 de diciembre de 2026 — Implementación del API Gateway y autenticación JWT (issues #43, #44, #58, #59 y #78)


**Integrante participante:** CORONEL GOMEZ KHRIZ ALEXANDER.


### Actividades realizadas


- Creación del proyecto API Gateway con Spring Cloud Gateway y Java 21.
- Configuración del enrutamiento hacia el servicio de refuerzos.
- Implementación de autenticación y autorización mediante JWT.
- Configuración externa de credenciales y clave de firma.
- Construcción del Dockerfile multi-stage.
- Integración del Gateway con Docker Compose.
- Pruebas de comunicación y autenticación.


### Problemas y comportamientos observados


Durante la compilación inicial se presentó un error de sintaxis en el archivo pom.xml. También se detectaron problemas de indentación en Docker Compose y ausencia de variables de entorno en el clon utilizado.


### Solución y recuperación


Se corrigieron los archivos de configuración y se generaron las variables de entorno necesarias. Se utilizaron redes internas para la comunicación entre servicios, dejando únicamente el Gateway con un puerto publicado en el nuevo entorno.


### Resultados obtenidos


- Compilación satisfactoria del API Gateway.
- Cuatro contenedores en estado healthy.
- Consulta autenticada con HTTP 200.
- Rechazo de solicitudes sin token mediante HTTP 401.
- Rechazo de tokens inválidos mediante HTTP 401.
- Ocho capturas de evidencia.


La autenticación implementada corresponde al alcance de demostración de E2.


### Evidencias


- **Commit:** [e0a1748](https://github.com/Yukisan-uwo/PFC-SGRA/commit/e0a17482155274ac35d38e75234f133f18baa56d).
- **Implementación:** [API Gateway](gateway/).
- **Configuración:** [Docker Compose](docker-compose.yml).
- **Capturas:** [Evidencias del Gateway](evidencias/E2/gateway/).
- **Issues:** #43, #44, #58, #59 y #78.


### Tiempo dedicado


4 horas.




## 4 de diciembre de 2026 — R16.1: Ampliación del respaldo bibliográfico de E2


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisé las referencias bibliográficas existentes de E1 y los avances de las secciones técnicas de E2 para identificar las decisiones y afirmaciones que requieren respaldo científico o normativo adicional.


- Realicé la búsqueda de nuevas fuentes considerando los siguientes criterios:


- Publicaciones desde 2021.
- Pertinencia respecto a las decisiones técnicas del SGRA.
- Preferencia por artículos de revistas científicas indexadas.
- Disponibilidad de DOI para las publicaciones científicas.
- Disponibilidad de versiones de acceso abierto.
- Procedencia oficial de la documentación técnica.


- Incorporé 25 referencias bibliográficas adicionales, distribuidas en:


- 11 artículos de revistas científicas.
- 2 publicaciones de congresos científicos.
- 12 fuentes normativas y de documentación técnica oficial.


- Las fuentes seleccionadas abarcan el diseño de API REST, OpenAPI, seguridad, autenticación, autorización, comunicación asíncrona, contenerización, resiliencia, limitación de solicitudes y manejo de fallos.


### Decisiones y acuerdos


- Superar el mínimo de cuatro referencias nuevas solicitado
  por la rúbrica, priorizando las necesidades de fundamentación.
- Mantener un único archivo `referencias.bib`, debido al
  carácter acumulativo del informe.
- Conservar las referencias existentes de E1.
- Diferenciar las publicaciones científicas de los estándares
  y la documentación técnica oficial.
- Utilizar referencias científicas para respaldar fundamentos
  y documentación oficial para características específicas
  de protocolos, herramientas y tecnologías.
- Evitar utilizar citas como respaldo de resultados
  experimentales propios o decisiones particulares que
  todavía requieren validación.


### Validaciones


Durante la revisión se contrastaron los DOI,
títulos, autores, años y datos editoriales de las fuentes
seleccionadas.


Se identificaron discrepancias en algunos metadatos,
principalmente en los nombres de autores y los datos de
publicación, por lo que se ajustaron las entradas BibTeX
antes de incorporarlas al repositorio.


La comprobación independiente de la indexación y la revisión
definitiva de la bibliografía deberán complementarse
mediante R16.3 (#112).


### Actividades pendientes


Actualizar los trabajos relacionados y coordinar la
incorporación de las nuevas citas en los apartados
técnicos correspondientes mediante R16.2 (#111).


### Evidencias


- **Issue:** [#110](https://github.com/Yukisan-uwo/PFC-SGRA/issues/110).


- **Commit:** [`e197cb09`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/e197cb09d1244f05620d24a969421eccecef9b88).
- **Archivo actualizado:** [referencias.bib](docs/referencias/referencias.bib).
- **Issue asociado:** [#110](https://github.com/Yukisan-uwo/PFC-SGRA/issues/110).



### Tiempo dedicado


1 hora.


## 4 de diciembre de 2026 — Limitación de solicitudes y manejo de errores del Gateway (issues #44 y #78)


**Integrante participante:** CORONEL GOMEZ KHRIZ ALEXANDER.


### Actividades realizadas


- Implementación de un filtro de limitación de solicitudes.
- Configuración de límites por dirección IP y usuario autenticado.
- Configuración de tiempos de conexión y lectura.
- Implementación del manejo de excepciones de comunicación.
- Pruebas de indisponibilidad, recuperación y timeout.
- Simulación de una respuesta HTTP inválida mediante un servidor temporal.


### Problemas y comportamientos observados


Las respuestas de infraestructura requerían incorporar el campo type para mantener la estructura de errores definida en el contrato OpenAPI.


### Solución y recuperación


Se unificó la estructura de las respuestas mediante application/problem+json. Se realizaron pruebas controladas de detención y suspensión del servicio de refuerzos, además de utilizar un servidor temporal para comprobar el HTTP 502.


### Resultados obtenidos


- Límite de cinco solicitudes de autenticación por minuto comprobado.
- 60 consultas autenticadas con HTTP 200 y una adicional rechazada con HTTP 429.
- HTTP 502 ante una respuesta HTTP inválida.
- HTTP 503 ante la indisponibilidad del servicio.
- HTTP 504 ante el agotamiento del tiempo de espera.
- Recuperación de la comunicación mediante HTTP 200.
- Seis capturas adicionales de evidencia.


### Evidencias


- **Commit:** [9a92379](https://github.com/Yukisan-uwo/PFC-SGRA/commit/9a923790cf499104ddfe160f41e9814b84a7cfe0).
- **Implementación:** [API Gateway](gateway/).
- **Capturas:** [Evidencias del Gateway](evidencias/E2/gateway/).
- **Issues:** #44 y #78.


### Tiempo dedicado


45 minutos.


## 4 de diciembre de 2026 — Documentación del Gateway y seguridad (issues #43, #44, #58 y #59)


**Integrante participante:** CORONEL GOMEZ KHRIZ ALEXANDER.


### Actividades realizadas


- Verificación del rechazo de tokens expirados.
- Comprobación de la autorización basada en roles.
- Documentación de las rutas del Gateway.
- Registro de las políticas de limitación y manejo de errores.
- Documentación del ciclo de tokens y gestión de secretos.
- Compilación y revisión del informe.


### Resultados obtenidos


- HTTP 401 ante un token expirado.
- HTTP 403 ante permisos insuficientes.
- HTTP 200 con un token válido y autorizado.
- Apartados de Gateway y seguridad actualizados.
- Dieciséis capturas de evidencia acumuladas.


Se diferenciaron las funcionalidades implementadas de aquellas previstas para la arquitectura definitiva.


### Evidencias


- **Commit:** [685536f](https://github.com/Yukisan-uwo/PFC-SGRA/commit/685536f340291405dbb3039782f481ee363d5b52).
- **Documentación:** [Gateway](docs/secciones/e2-gateway.tex) y [Seguridad](docs/secciones/e2-seguridad.tex).
- **Capturas:** [Evidencias del Gateway](evidencias/E2/gateway/).
- **Issues:** #43, #44, #58 y #59.


### Tiempo dedicado


30 minutos.


## 4 de diciembre de 2026 — Documentación y validación OpenAPI (issues #104, #43 y #44)


**Integrante participante:** CORONEL GOMEZ KHRIZ ALEXANDER.


### Actividades realizadas


- Especificación de la operación de inicio de sesión.
- Documentación de la consulta autenticada de asignaturas.
- Definición de parámetros, esquemas y respuestas HTTP.
- Incorporación de las operaciones al contrato modular.
- Validación y consolidación mediante Redocly CLI.
- Visualización del contrato en Swagger Editor.


### Resultados obtenidos


- Dos operaciones documentadas mediante OpenAPI 3.0.3.
- Validación del contrato modular en 49 ms.
- Consolidación inicial en 26 ms.
- Validación del consolidado en 25 ms.
- Dos capturas adicionales de evidencia.


Queda pendiente incorporar las operaciones del recorrido funcional definitivo.


### Evidencias


- **Commit:** [8272da3](https://github.com/Yukisan-uwo/PFC-SGRA/commit/8272da3225f77949e786275f981996fbb5ce2763).
- **Contrato:** [OpenAPI](api/openapi.yaml).
- **Capturas:** [Evidencias del Gateway](evidencias/E2/gateway/).
- **Issues:** #104, #43 y #44.


### Tiempo dedicado


45 minutos.


## 4 de diciembre de 2026 — Verificación de credenciales y cierre del Gateway


**Integrante participante:** CORONEL GOMEZ KHRIZ ALEXANDER.


### Actividades realizadas


- Verificación de la exclusión del archivo .env.
- Comprobación de las ocho variables sensibles en los archivos versionados.
- Revisión de la configuración externa de credenciales.
- Revisión de los criterios de cierre del Gateway y seguridad.


### Resultados obtenidos


- Ocho variables sensibles verificadas sin coincidencias en los archivos de texto versionados.
- Archivo .env excluido del repositorio.
- Gateway y autenticación comprobados para el recorrido inicial de E2.


### Evidencias


- [Verificación de secretos](evidencias/E2/gateway/19-verificacion-secretos.png).
- Issues: #42, #43, #44, #57, #58 y #59.


### Tiempo dedicado


10 minutos.


## 4 de diciembre de 2026 — Mecanismos de comunicación entre microservicios (issue #51)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Revisé la tabla de interacciones entre microservicios y clasifiqué cada una según requiriera respuesta inmediata o admitiera procesamiento diferido. Distinguí los comandos, que solicitan una acción al servicio propietario, de los eventos, que comunican un resultado ya confirmado.
- Incorporé la subsección «Mecanismos de comunicación de E2» en «Modelo de comunicación entre servicios», después de la comprobación de E1. Añadí el inventario de interacciones, la comparación de alternativas síncronas (REST, Java RMI y gRPC) y asíncronas (Outbox con HTTP, RabbitMQ o Kafka), la evaluación multicriterio ponderada y la justificación de la propuesta.
- Separé la consulta de disponibilidad, que no reserva el espacio, de la revalidación que modifica una asignación. La cancelación iniciada por el gestor se resolvió por REST para conocer la decisión de MS01; la liberación de la reserva queda como operación diferida.
- Precisé que la confirmación del broker no acredita que MS02 haya asignado un aula ni que MS04 haya enviado el correo. Diferencié la publicación con `mandatory` sin ruta, la confirmación del publicador y el reconocimiento del consumidor tras persistir su resultado local.
- Añadí tres guías oficiales de RabbitMQ y una de Spring Framework a la bibliografía, y reutilicé la referencia de Transactional Outbox y los estudios comparativos de comunicación y colas.


### Problemas y comportamientos observados


La propuesta inicial usaba «HTTP» como etiqueta de una alternativa asíncrona cuando en realidad se trataba de Outbox con entrega HTTP. La evaluación multicriterio debía comprobar la suma de pesos y el recálculo de las puntuaciones. Además, el ADR-004 aún se esta editando: la decisión formal corresponde a Khriz en el issue #75, y el diseño de mensajes al issue #52.


### Solución y recuperación


Renombré la alternativa como «Outbox + HTTP». Dejé la decisión como propuesta sujeta al acuerdo del equipo en el ADR-004 del cual se esta por subir por Khriz, y aclaré que una sola instancia de RabbitMQ constituye un punto de fallo.


### Resultados obtenidos


- La subsección justifica REST para las operaciones que requieren respuesta inmediata y RabbitMQ con Transactional Outbox para las diferidas, con consumidores idempotentes.
- La propuesta distingue los tiempos de respuesta inicial y de resultado definitivo, y no atribuye a REST ni a RabbitMQ resultados experimentales que no se han medido.
- Verifiqué la compilación con pdfLaTeX y Biber en un directorio temporal: 127 páginas, sin referencias sin resolver. `git diff --check` no reportó errores.


### Evidencias


- **Issue:** [#51 — Interacciones y mecanismos de comunicación](https://github.com/Yukisan-uwo/PFC-SGRA/issues/51).
- **Documentación:** [modelo de comunicación entre servicios](docs/secciones/09-comunicacion.tex) y [referencias](docs/referencias/referencias.bib).


### Tiempo dedicado


2 horas.


## 5 de diciembre de 2026 — R16.2: Actualización de trabajos relacionados y sustento bibliográfico


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisé los antecedentes funcionales, los fundamentos teóricos existentes y las decisiones arquitectónicas documentadas por los integrantes del equipo para identificar los aspectos que requerían ampliación y respaldo bibliográfico.


- Actualicé el archivo `05-relacionados.tex`, conservando los antecedentes funcionales y reorganizando los fundamentos teóricos en los siguientes apartados:


- Descomposición, modularidad y servicios.
- Migración y propiedad de datos.
- Comunicación síncrona, mensajería y tecnologías.
- Diseño y evolución de contratos de API.
- Seguridad y control de acceso.
- Resiliencia y tolerancia a fallos.
- Contenerización y seguridad operativa.
- Síntesis de criterios arquitectónicos.


- Incorporé fundamentos relacionados con las decisiones arquitectónicas del SGRA, incluyendo los patrones Anti-Corruption Layer, Database per Service, Cache-Aside, Transactional Outbox, API Gateway y Gateway Routing, además de los mecanismos de seguridad, resiliencia y contenerización.


- Actualicé `openapi-diseno.tex` para incorporar el sustento científico y normativo de las convenciones del contrato, la semántica HTTP, la representación de errores, la organización modular y el procedimiento de consolidación mediante Redocly CLI.


- Agregué siete referencias normativas y de documentación técnica oficial al archivo bibliográfico acumulativo:


- Especificación OpenAPI 3.0.3.
- Anti-Corruption Layer.
- API Gateway.
- Gateway Routing.
- Networking in Compose.
- Docker Volumes.
- RFC 5789: método PATCH.


- También actualicé los criterios bibliográficos registrados en `17-referencias.tex` y preparé la distribución de fuentes pertinentes para los responsables de arquitectura, desarrollo y calidad.


### Decisiones y acuerdos


- Mantener la continuidad del informe acumulativo, evitando
  organizar los fundamentos teóricos por entregas académicas.
- Conservar los antecedentes funcionales y científicos
  pertinentes de la documentación anterior.
- Relacionar las afirmaciones técnicas con referencias
  bibliográficas específicas.
- Diferenciar los fundamentos teóricos, las decisiones
  arquitectónicas propias y los resultados experimentales.
- Evitar duplicar los detalles de implementación en los
  fundamentos teóricos.
- Incorporar referencias normativas anteriores a 2021
  únicamente cuando correspondan a las especificaciones
  utilizadas, sin contabilizarlas como publicaciones
  científicas recientes.
- Mantener la bibliografía centralizada mediante BibLaTeX
  y Biber, sin incorporar referencias no utilizadas de
  manera artificial.


### Resultados obtenidos


Actualización de los trabajos relacionados y los fundamentos
teóricos, integración del sustento bibliográfico de las
decisiones arquitectónicas y publicación del informe
consolidado en el repositorio.


### Evidencias


- **Issue:** [#111](https://github.com/Yukisan-uwo/PFC-SGRA/issues/111).


- **Commit:** [`a8cb499`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/a8cb499).
- **Issue asociado:** [#111](https://github.com/Yukisan-uwo/PFC-SGRA/issues/111).
- **Archivos actualizados:**
  - `docs/secciones/05-relacionados.tex`
  - `docs/secciones/e2/openapi-diseno.tex`
  - `docs/secciones/17-referencias.tex`
  - `docs/referencias/referencias.bib`
  - `docs/main.pdf`


### Tiempo dedicado


1 hora y 30 min.


## 5 de diciembre de 2026 — Validación y actualización de requisitos (issue #96)


**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.


### Actividades realizadas


- Revisión de las dos entrevistas docentes.
- Comparación con las 14 respuestas estudiantiles.
- Evaluación de las 11 propuestas de modificación.
- Coordinación con el equipo sobre los cambios.
- Actualización de los requisitos y criterios de aceptación.
- Revisión de los requisitos no funcionales.


### Resultados obtenidos


- Cinco propuestas aceptadas con ajustes.
- Tres propuestas diferidas.
- Dos propuestas pendientes de información.
- Una propuesta que conserva el alcance actual.
- Se mantienen los 15 RF y los seis RNF.


### Evidencias


- **Commit:** [8788551](https://github.com/Yukisan-uwo/PFC-SGRA/commit/87885511e34c1610471b55eceebb26c1940d9c1f).
- **Issue:** #96.
- **Documentación:** [Requisitos](docs/secciones/06-requisitos.tex).
- **Validación:** [Matriz de requisitos](docs/secciones/e2/validacion-requisitos.tex).


### Tiempo dedicado


2 horas.


## 5 de diciembre de 2026 — Verificación bibliográfica (issue #112)


**Integrante participante:** ZAMBRANO PARRAGA LUIS MARIO.


### Actividades realizadas


- Comparación de las referencias de E1 y E2.
- Revisión de las entradas generadas por Biber.
- Comprobación de DOI e indexación de revistas.
- Verificación de los mínimos bibliográficos.


### Resultados obtenidos


- 74 referencias compiladas.
- 38 referencias nuevas compiladas.
- 28 artículos de revista.
- 12 artículos con DOI e indexación comprobados.
- Cumplimiento de los mínimos bibliográficos de E2.


### Evidencias


- **Commit:** [45f791c](https://github.com/Yukisan-uwo/PFC-SGRA/commit/45f791c).
- [Registro de verificación](evidencias/E2/bibliografia/verificacion-referencias.md).
- **Issue:** #112.


### Tiempo dedicado


30 minutos.
## 5 de diciembre de 2026 — Comunicación asíncrona y diagramas C4 nivel 3 (issues #52 y #102)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Especifiqué la comunicación asíncrona de E2 en «Modelo de comunicación entre servicios», a continuación del análisis de mecanismos. Documenté la envoltura común, el catálogo de dos comandos y cuatro eventos, sus campos obligatorios y anulables, el contexto de los avisos y la resolución de destinatarios.
- Separé el aviso del refuerzo, que se emite al persistir una reprogramación aunque el espacio siga pendiente, de la decisión posterior sobre la reserva. Precisé cómo se evita que una confirmación tardía modifique el horario vigente y que una liberación antigua afecte una reserva revalidada.
- Definí la topología de RabbitMQ con exchanges directos, colas durables y colas de fallos; el Outbox con reclamación y vencimiento; la diferencia entre confirmación del broker, `ACK` del consumidor y resultado de negocio; la idempotencia por mensaje y operación; y la política inicial de reintentos y transferencia a la DLQ.
- Justifiqué con Lamport por qué se usan versiones del dominio y revisiones en lugar de relojes lógicos, y mantuve el diseño como propuesta sujeta al ADR-004.
- Elaboré las cinco vistas C4 de nivel 3 para MS01 a MS05 y las exporté a PDF desde sus archivos editables en `docs/diagramas/E2/`. Redacté la explicación de cada vista y un apartado de consistencia con los niveles anteriores.
- Ajusté la ruta de las imágenes preliminares en `docs/main.tex` para que la compilación encuentre los archivos organizados por entrega.


### Problemas y comportamientos observados


La vista de contenedores que muestra el informe corresponde a E1, mientras que los diagramas de componentes representan la arquitectura de E2. Los PDF de los diagramas aún no existían en `docs/figuras/E2/` y las rutas preliminares dependían de una carpeta reemplazada. Durante la primera compilación, el diagrama de MS01 y el pie de figura no cabían en la misma página horizontal.


### Solución y recuperación


Expliqué la diferencia entre ambas vistas y conservé el fuente de contenedores de E2 como referencia. Exporté las figuras desde los archivos `.drawio` y ajusté su altura; cada diagrama queda en una página horizontal con su explicación y su pie. Corregí la ruta de las imágenes preliminares en `graphicspath`.


### Resultados obtenidos


- La especificación cubre productores, consumidores, condiciones de publicación, esquemas, recuperación, duplicados y orden, en correspondencia con RF01–RF15.
- Los cinco diagramas de componentes son legibles y mantienen los nombres, límites y relaciones de la descomposición y de la propiedad de datos.
- Verifiqué la compilación con pdfLaTeX y Biber en un directorio temporal: 155 páginas, sin referencias sin resolver. `git diff --check` no reportó errores.


### Evidencias


- **Issues:** [#52](https://github.com/Yukisan-uwo/PFC-SGRA/issues/52) y [#102](https://github.com/Yukisan-uwo/PFC-SGRA/issues/102).
- **Documentación:** [modelo de comunicación](docs/secciones/09-comunicacion.tex), [arquitectura](docs/secciones/08-arquitectura.tex) y [referencias](docs/referencias/referencias.bib).
- **Diagramas:** [fuentes editables](docs/diagramas/E2/) y [figuras PDF](docs/figuras/E2/).


### Tiempo dedicado


5 horas.




## 5 de diciembre de 2026 — R05.2: Construcción de componentes reutilizables del contrato OpenAPI


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisé los requisitos funcionales actualizados, la descomposición en microservicios, los mecanismos de comunicación y las operaciones de autenticación y consulta académica incorporadas en la prueba de concepto.


- Construí los componentes reutilizables del contrato OpenAPI 3.0.3, organizando los modelos correspondientes a los cinco microservicios:


- MS01: solicitudes, programación, participación,
  asistencia, cierre, recursos, historial y seguimiento.
- MS02: espacios físicos, disponibilidad, reservas,
  asignaciones y jurisdicciones.
- MS03: autenticación, cuentas, roles, permisos,
  auditoría, respaldos e identidad visual.
- MS04: notificaciones, intentos de envío y
  configuración SMTP.
- MS05: referencias académicas adaptadas, matrículas,
  asignaciones docentes, horarios y ocupación institucional.


- Completé los parámetros reutilizables, las respuestas HTTP, los errores basados en RFC 9457, las respuestas binarias y los ejemplos con datos sintéticos.


- El catálogo resultante contiene:


| Tipo de componente | Cantidad |
| --- | ---: |
| Esquemas | 124 |
| Parámetros | 35 |
| Respuestas | 18 |
| Ejemplos | 9 |
| Esquemas de seguridad | 1 |
| **Total** | **187** |


- Registré los componentes mediante referencias `$ref` en `openapi-root.yaml` y generé la especificación consolidada `openapi.yaml` mediante Redocly CLI.


- Actualicé la documentación técnica en `api/README.md` y `openapi-diseno.tex`, incorporando la distribución de componentes, las decisiones de representación y los resultados de validación.


### Decisiones y acuerdos


- Diferenciar los modelos de intercambio de las
  estructuras internas de persistencia.
- Utilizar identificadores locales numéricos de 64 bits.
- Diferenciar las referencias académicas adaptadas
  mediante MS05 de los identificadores locales.
- Mantener estados independientes para refuerzos,
  reservas, participación, asistencia y notificaciones.
- Incorporar versiones de programación para relacionar
  reservas y respuestas con el horario correspondiente.
- Reutilizar estructuras de paginación mediante `allOf`.
- Separar los modelos de entrada y salida para evitar
  la exposición de credenciales e información privada.
- Representar los archivos mediante multipart y
  respuestas binarias.
- Mantener la compatibilidad con las operaciones
  implementadas en la prueba de concepto.
- Distinguir la validación estructural del contrato
  de las comprobaciones funcionales de implementación.


### Solución y recuperación


Las comprobaciones parciales realizadas mediante
Redocly CLI 2.87.0 obtuvieron los siguientes resultados:


| Comprobación | Tiempo | Resultado |
| --- | ---: | --- |
| Tipos comunes y enumeraciones | 34 ms | Válido |
| MS01 | 59 ms | Válido |
| MS02 | 103 ms | Válido |
| MS03 | 99 ms | Válido |
| MS04 | 84 ms | Válido |
| MS05 | 107 ms | Válido |
| Contrato consolidado | 75 ms | Válido |


Se comprobó adicionalmente la ausencia de nombres
superiores duplicados en los archivos de componentes.


### Resultados obtenidos


Catálogo de 187 componentes reutilizables incorporado
al contrato OpenAPI del SGRA, con validación estructural
satisfactoria y publicación en el repositorio principal.


### Evidencias


- **Issue:** [#48](https://github.com/Yukisan-uwo/PFC-SGRA/issues/48).


- **Commit:** [`27be5a0`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/27be5a0).
- **Issue:** [#48](https://github.com/Yukisan-uwo/PFC-SGRA/issues/48).
- **Herramienta de validación:** Redocly CLI 2.87.0.
- **Archivos principales:**
  - `api/components/schemas.yaml`
  - `api/components/parameters.yaml`
  - `api/components/responses.yaml`
  - `api/components/examples.yaml`
  - `api/openapi-root.yaml`
  - `api/openapi.yaml`
  - `api/README.md`
  - `docs/secciones/e2/openapi-diseno.tex`


### Tiempo dedicado


1 hora y 30 min.


## 5 de diciembre de 2026 — Actualización de las vistas C4 de E2 (issue #102)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Revisé los diagramas editables de contexto y contenedores de E2 y completé la parte que faltaba para cerrar el issue: las figuras de los niveles 1 y 2 todavía no estaban incorporadas al informe.
- Exporté ambas vistas a PDF con el mismo procedimiento utilizado para los componentes y las guardé en `docs/figuras/E2/`.
- Añadí «Actualización del contexto para E2» con la explicación de los cinco perfiles institucionales y las integraciones con el SGA, Gmail, Azure Blob Storage y Groq.
- Añadí «Actualización de contenedores para E2» con la transición al API Gateway, los cinco microservicios y sus bases privadas, además de la comunicación propuesta con REST y RabbitMQ.
- Actualicé el apartado de consistencia del nivel 3 para que las vistas de componentes remitan a las nuevas figuras de E2, conservando las de E1 como antecedente.


### Problemas y comportamientos observados


El issue #102 se había avanzado con las vistas de componentes, pero el informe seguía mostrando el contexto y los contenedores de E1. Faltaba explicar la actualización de ambos niveles y enlazar las nuevas figuras con el resto de la arquitectura.


### Resultados obtenidos


- Los tres niveles C4 cuentan con figura y explicación propia: contexto, contenedores y componentes.
- Las vistas de E2 mantienen nombres, límites y relaciones coherentes con la descomposición, la propiedad de datos y los mecanismos de comunicación.
- Verifiqué la compilación con pdfLaTeX y Biber en un directorio temporal: 157 páginas, sin referencias sin resolver. `git diff --check` no reportó errores.


### Evidencias


- **Issue:** [#102 — Diagramas C4 y actualización de la arquitectura](https://github.com/Yukisan-uwo/PFC-SGRA/issues/102).
- **Documentación:** [Arquitectura](docs/secciones/08-arquitectura.tex).
- **Figuras:** [contexto](docs/figuras/E2/c4-e2-nivel-1-contexto.pdf) y [contenedores](docs/figuras/E2/c4-e2-nivel-2-contenedores.pdf) de E2.


### Tiempo dedicado


15 minutos.


## 5 de diciembre de 2026 — Análisis del levantamiento docente (issue #95)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Redacté el apartado «Levantamiento actual con docentes» siguiendo la estructura del apartado estudiantil: metodología, proceso actual, trazabilidad de hallazgos, expectativas y limitaciones.
- Adapté el tratamiento a dos entrevistas cualitativas. En lugar de porcentajes y gráficos, incluí una matriz que relaciona cada hallazgo con sus requisitos y con las responsabilidades de MS01, MS02, MS04 y MS05.
- Separé el refuerzo por dificultades de comprensión de la recuperación de clases por ausencia docente, y dejé explícito que una actividad de apoyo dentro de clase no se registra automáticamente como solicitud.
- Distinguí los tiempos de 20–30 minutos y 45 minutos o más declarados por D01 como coordinación manual, no como rendimiento del SGRA. Traté la disponibilidad ampliada, los recordatorios y el acceso desde varios dispositivos como propuestas, sin modificar los requisitos vigentes.
- Unifiqué la modalidad de D02 como virtual en el análisis consolidado y en la guía de entrevista.


### Problemas y comportamientos observados


El apartado docente seguía con el marcador pendiente, aunque los instrumentos y registros ya estaban en el informe. El análisis consolidado mantenía la modalidad de D02 como «por confirmar», en contraste con su ficha. El cierre del issue exige verificar el consentimiento y el acta firmada o audio autorizado de al menos una entrevista.


### Resultados obtenidos


- El levantamiento docente cuenta con hallazgos analizados y vinculados con los requisitos y la descomposición en microservicios.
- Las limitaciones del registro automático de D02 y el carácter exploratorio de la muestra quedaron documentados.
- Verifiqué la compilación con pdfLaTeX y Biber en un directorio temporal: 160 páginas, sin referencias sin resolver. `git diff --check` no reportó errores.


### Evidencias


- **Issue:** [#95 — Entrevistas a docentes y restricciones del dominio](https://github.com/Yukisan-uwo/PFC-SGRA/issues/95).
- **Documentación:** [Levantamiento con docentes](docs/secciones/e2/contexto-docentes.tex) y [registros de entrevistas](docs/secciones/e2-levantamiento.tex).
- **Respaldo:** [análisis consolidado](evidencias/levantamiento/E2/docentes/analisis-resultados.md) y [guía de entrevista](evidencias/levantamiento/E2/docentes/guia-entrevista.md).


### Tiempo dedicado


15 minutos.


## 5 de diciembre de 2026 — Especificación de operaciones REST por dominio (issue #49)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Derivé las operaciones REST de los requisitos RF01–RF15 y de las responsabilidades de los cinco microservicios. Reutilicé los esquemas, parámetros y respuestas existentes y añadí los esquemas necesarios para las nuevas consultas y operaciones.
- Separé las rutas externas, previstas para el API Gateway, de las consultas y coordinaciones internas entre servicios. Los comandos de reserva y los eventos que generan avisos permanecen en RabbitMQ.
- Distinguí la aceptación de una solicitud y su programación inicial de la petición de cambio de horario, la confirmación docente, la respuesta del estudiante y el retiro individual. Conservé los métodos y las rutas de las cuatro operaciones ya especificadas y ajusté la respuesta paginada de solicitudes de reprogramación a la propiedad `content`.
- Regeneré el contrato externo y documenté la distribución de operaciones, la trazabilidad, las rutas representativas y los resultados de validación en el apartado «Operaciones REST de los dominios».


### Problemas y comportamientos observados


Los componentes de OpenAPI ya existían, pero faltaban las rutas que los vinculaban con los requisitos. También era necesario distinguir una operación registrada de su resultado final: una programación presencial puede quedar pendiente de espacio y un HTTP 202 para respaldo o restauración indica que se aceptó el trabajo, no que haya terminado.


### Resultados obtenidos


- Incorporé 85 operaciones planificadas: 64 externas y 21 internas. El inventario acumulado reúne 91, incluidas cuatro operaciones planificadas previas de Refuerzos y dos implementadas de la prueba de concepto.
- Validé las fuentes modulares y los contratos consolidados con Redocly CLI 2.87.0. La revisión de referencias, parámetros de ruta, ejemplos y trazabilidad contractual no reportó errores. No se ejecutaron pruebas funcionales de las operaciones planificadas.
- Verifiqué la compilación del informe con pdfLaTeX y Biber en un directorio temporal: 174 páginas, sin referencias sin resolver. `git diff --check` pasó.


### Evidencias


- **Issue:** [#49 — Especificar las operaciones REST derivadas de los dominios](https://github.com/Yukisan-uwo/PFC-SGRA/issues/49).
- **Documentación:** [Operaciones REST de los dominios](docs/secciones/e2/openapi-dominios.tex).
- **Contratos:** [fuente externa](api/openapi-root.yaml), [consolidado externo](api/openapi.yaml) y [fuente interna](api/internal/openapi.yaml).


### Tiempo dedicado


1 hora y media.


## 5 de diciembre de 2026 — L01.4: Actualización del contexto y levantamiento de información


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Actualicé los apartados del informe relacionados con el contexto, la metodología del levantamiento y la procedencia de los requisitos del SGRA.


- Diferencié el levantamiento histórico de junio de 2025 del realizado durante diciembre de 2026, conservando los antecedentes del proyecto y sus referencias.


- Integré la metodología del levantamiento actual, considerando la encuesta aplicada a catorce estudiantes y las dos entrevistas realizadas a docentes.


- Actualicé el análisis estudiantil para relacionar los hallazgos con las decisiones de validación de requisitos documentadas por el responsable de calidad.


- Organicé el anexo del levantamiento actual, incorporando el inventario de instrumentos, respuestas anonimizadas, resultados descriptivos y capturas de Microsoft Forms.


- Establecí referencias cruzadas entre el contexto, los resultados del levantamiento, la validación de requisitos y los anexos de evidencias.


### Decisiones y acuerdos


- Mantener diferenciadas las evidencias históricas
  y actuales.
- Conservar la autoría de las contribuciones realizadas
  por los integrantes del equipo.
- Evitar la duplicación de tablas, gráficos y resultados
  mediante referencias cruzadas.
- Mantener las limitaciones metodológicas del
  levantamiento exploratorio.
- No publicar los datos identificativos contenidos
  en las respuestas originales de la encuesta.
- Mantener el issue abierto hasta comprobar la
  integración definitiva de los hallazgos docentes
  y las autorizaciones correspondientes.


### Solución y recuperación


Durante la publicación se presentó inicialmente
un error de conectividad con GitHub al intentar
establecer una conexión HTTPS.


Una vez recuperada la conexión, se continuó con
la actualización documental.


### Resultados obtenidos


Integración documental del levantamiento actual
publicada en el repositorio principal, con
diferenciación temporal de las evidencias y
referencias a la validación de requisitos.


Queda pendiente la comprobación definitiva de
las contribuciones docentes y sus autorizaciones
para proceder al cierre de L01.4.


### Evidencias


- **Issue:** [#97](https://github.com/Yukisan-uwo/PFC-SGRA/issues/97).


- **Commit:** [`39f60c7`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/39f60c7b9a7d275c5645b7ef90475725a1ad49e6).
- **Issue:** [#97](https://github.com/Yukisan-uwo/PFC-SGRA/issues/97).
- **Archivos principales:**
  - `docs/secciones/03-contexto.tex`
  - `docs/secciones/06-requisitos.tex`
  - `docs/secciones/e2/contexto-estudiantes.tex`
  - `docs/secciones/e2-levantamiento.tex`
  - `docs/secciones/18-evidencias.tex`
  - `docs/main.pdf`



### Tiempo dedicado


40 min.


## 5 de diciembre de 2026 — R10.1: Matriz de trazabilidad RF–servicio–operación


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Se revisaron las operaciones REST y los contratos de mensajería incorporados por el responsable de arquitectura, contrastándolos con los requisitos funcionales actualizados y los componentes reutilizables de OpenAPI.


- Se elaboró la matriz de trazabilidad, relacionando:


- 21 identificadores de requisitos funcionales,
  incluyendo el desglose de RF13.
- Cinco microservicios de negocio.
- 70 operaciones REST externas.
- 21 operaciones REST internas.
- Dos comandos y seis eventos asíncronos.


- Se diferenciaron los servicios responsables de los colaboradores, así como las operaciones planificadas, implementadas y respaldadas por evidencias de ejecución.


- También se conservaron las relaciones con los requisitos históricos y las modificaciones derivadas del levantamiento actual mediante referencias cruzadas.


### Decisiones y acuerdos


- Utilizar solicitudReservaId en las operaciones
  que gestionan el ciclo de vida de una solicitud.
- Mantener reservaId como identificador de la
  reserva efectiva.
- Separar las operaciones REST externas e internas
  dentro de la matriz.
- Diferenciar cobertura documental de implementación.
- Mantener RF13 como requisito agrupador.
- Reservar la verificación integral de cobertura
  para el issue #69.


### Problemas y comportamientos observados


Las operaciones REST de gestión de reservas utilizaban
reservaId como parámetro de ruta, incluso cuando la
solicitud todavía no disponía de una reserva efectiva.


Esta inconsistencia impedía identificar correctamente
una solicitud pendiente durante su asignación, rechazo,
consulta o cancelación.


### Solución y recuperación


Se armonizaron cinco rutas externas y una interna
del microservicio de Espacios, utilizando
solicitudReservaId como identificador estable de la
solicitud durante su ciclo de vida.


Se conservaron los operationId existentes, el estado
CONFIRMADA y el identificador reservaId para representar
la reserva efectiva.


Se actualizaron los parámetros, referencias, descripciones
y contratos consolidados correspondientes.


Adicionalmente, se corrigió la asociación de la operación
consultarIntentosEnvio con RF14, diferenciándola de las
funcionalidades administrativas de configuración SMTP
correspondientes a RF13.5.


### Resultados obtenidos


Matriz de trazabilidad completada y contratos REST
armonizados, manteniendo un total de 202 componentes
reutilizables, 91 operaciones REST y ocho mensajes
asíncronos.


Quedan pendientes la consolidación definitiva del
contrato y la documentación de endpoints representativos
(#105), así como la verificación integral de cobertura
(#69).


### Validaciones


Según los resultados obtenidos mediante las herramientas
de validación:


- Validación de los contratos OpenAPI externos e internos
  mediante Redocly CLI 2.87.0.
- Regeneración del contrato consolidado.
- Comprobación de 15 archivos YAML.
- Resolución de 2480 referencias.
- 250 comprobaciones de ejemplos y muestras.
- Verificación contractual de 11 escenarios de reserva.
- Comprobación de unicidad de operationId.
- Conservación de las dos operaciones implementadas
  en la prueba de concepto.
- Compilación del informe LaTeX con 181 páginas,
  sin citas ni referencias indefinidas.


Estas comprobaciones corresponden a la consistencia
documental y contractual, no a la ejecución de las
funcionalidades todavía planificadas.


### Evidencias


- **Issue:** [#68](https://github.com/Yukisan-uwo/PFC-SGRA/issues/68).


- **Commit:** [`49db3a4`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/49db3a455f696107c20895f79eda6bb2e0a54edf).
- **Issue:** [#68](https://github.com/Yukisan-uwo/PFC-SGRA/issues/68) — Cerrado.
- **Archivos principales:**
  - `docs/secciones/e2-trazabilidad.tex`
  - `api/paths/espacios.yaml`
  - `api/paths/notificaciones.yaml`
  - `api/components/parameters.yaml`
  - `api/internal/openapi.yaml`
  - `api/openapi-root.yaml`
  - `api/openapi.yaml`
  - `api/README.md`
  - `docs/main.pdf`



### Tiempo dedicado


1 hora y 30 min.


## 5 de diciembre de 2026 — Recorrido funcional y persistencia de MS01 y MS05 (issue #77)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Implementé el recorrido individual con MS01 y MS05 como procesos Spring Boot independientes, comunicación REST y bases PostgreSQL privadas.
- Añadí en MS05 las consultas internas de períodos, matrículas y contexto académico sobre un adaptador sintético del SGA. Las consultas dejan una traza en `db_integracion`.
- Implementé en MS01 la consulta de opciones académicas, el alta multipart y las consultas individual y paginada. La identidad académica se obtiene de la cuenta autenticada; la matrícula y la asignación docente se verifican de nuevo antes del alta.
- Separé los JWT del Gateway y del enlace MS01 → MS05 con claves independientes. Añadí migraciones Flyway, configuración del perfil `poc` y datasources por servicio.
- Persistí la solicitud y su evento `SolicitudRegistrada` en una misma transacción local. El evento queda pendiente en `outbox_refuerzos`.


### Problemas y comportamientos observados


El esqueleto existente solo ofrecía la consulta histórica de asignaturas. El nuevo recorrido conservó esa consulta y añadió persistencia y controles de acceso para las solicitudes. En la revisión final, las respuestas de error omitían el campo obligatorio `type` y los dos GET de solicitudes podían devolver HTTP `503` sin declararlo en OpenAPI. Corregí ambos desajustes y regeneré el contrato consolidado.


El daemon de Docker devolvió `permission denied`. Validé la configuración de Compose y ejecuté el recorrido con los JAR y un clúster PostgreSQL 17.7 aislado.


### Resultados obtenidos


- El alta válida devolvió HTTP `201`, con estado `PENDIENTE` y el docente obtenido de la validación académica. La consulta devolvió `200` incluso después de reiniciar ambos servicios.
- La matrícula inválida, la falta de docente y el motivo inválido devolvieron `422`. La caída de MS05 devolvió `503` sin generar un alta ni un evento. Un fallo inducido en Outbox también revirtió el alta.
- Verifiqué el rechazo de credenciales ausentes, inválidas o expiradas, así como del emisor, audiencia y sujeto incorrectos. Una segunda identidad recibió `403` al consultar directamente una solicitud ajena.
- Las conexiones cruzadas de `refuerzos_user` a `db_integracion` y de `integracion_user` a `db_refuerzos` fueron rechazadas. Verifiqué el contenido de EVT01 y su correlación con las consultas reales de MS05.
- Pasaron las cinco pruebas Maven, la validación de OpenAPI con Redocly CLI 2.87.0 y `git diff --check`.


### Evidencias


- **Issue:** [#77 — Implementar el recorrido funcional y la persistencia de los microservicios](https://github.com/Yukisan-uwo/PFC-SGRA/issues/77).
- **Procedimiento:** [Revisión final del recorrido MS01–MS05](evidencias/E2/recorrido-ms01-ms05/README.md).
- **Salida observada:** [Maven, HTTP y SQL](evidencias/E2/recorrido-ms01-ms05/salida.txt).


### Tiempo dedicado


3 horas.


## 5 de diciembre de 2026 — Integración del recorrido funcional (issue #78)


**Integrante participante:** Khriz Coronel.


### Actividades realizadas


- Elaboración del ADR-004.
- Incorporación de las rutas de solicitudes al Gateway.
- Configuración de autenticación y autorización.
- Integración del registro multipart.
- Verificación de persistencia en PostgreSQL.
- Ampliación del filtro de limitación de solicitudes.
- Pruebas de integración mediante Docker Compose.
- Documentación del procedimiento de ejecución, resultados
  de integración, persistencia y alcance funcional de E2.
- Corrección de los apartados de Gateway y seguridad
  conforme al recorrido funcional definitivo.
- Actualización de los aportes individuales,
  declaración de IA y registro de cambios.


### Resultados obtenidos


- Cuatro contenedores saludables.
- Registro de solicitudes mediante HTTP 201.
- Consultas autenticadas mediante HTTP 200.
- Rechazo de solicitudes sin token mediante HTTP 401.
- Persistencia comprobada en db_refuerzos y db_integracion.
- Registro del evento SolicitudRegistrada en Outbox.
- Conservación de la solicitud después del reinicio.
- 60 respuestas HTTP 200 y 5 respuestas HTTP 429
  en una prueba de 65 solicitudes.
- Ratificación del ADR-004 por el equipo, adoptando
  REST y RabbitMQ con Transactional Outbox.
- Actualización del contrato OpenAPI con seis operaciones
  externas y tres internas implementadas en la PoC.
- Validación de los contratos modular, interno y consolidado
  mediante Redocly CLI 2.87.0 sin errores.
- Actualización del README con las instrucciones del
  recorrido funcional, configuración de credenciales,
  persistencia y validación del contrato OpenAPI.


La publicación de eventos mediante RabbitMQ continúa
fuera del recorrido comprobado.


### Evidencias


- ADR-004.
- Capturas 20 a 31 de evidencias/E2/gateway/.
- Documentación de la prueba de concepto en LaTeX.
- Issues #75, #78, #79, #80, #85, #104, #118 y #121.


### Tiempo dedicado


5 horas.


## 5 de diciembre de 2026 — Configuración final de Docker Compose y persistencia (issue #62)


**Integrante participante:** Mario Zambrano.


**Rol:** Responsable de Calidad.


### Actividades realizadas


- Incorporé RabbitMQ 4.4.1 a la configuración de Docker Compose, considerando la decisión arquitectónica adoptada para la comunicación asíncrona.
- Configuré una red interna de mensajería y un volumen persistente para el broker.
- Actualicé las variables de entorno de ejemplo necesarias para su configuración.
- Verifiqué el arranque y estado de salud de los cinco contenedores.
- Comprobé el funcionamiento de RabbitMQ, el puerto AMQP 5672 y el virtual host `sgra`.
- Revisé la distribución de los contenedores en las tres redes de Docker.
- Realicé una prueba de persistencia mediante la recreación de los contenedores, conservando los volúmenes.
- Eliminé los datos temporales utilizados durante las pruebas.
- Actualicé el README, el apartado de contenerización y el anexo de evidencias del informe LaTeX.


### Problemas y comportamientos observados


La configuración anterior de Docker Compose no incorporaba todavía el broker de mensajería contemplado en la arquitectura de E2. Además, la documentación describía una composición anterior de los contenedores.


### Solución y recuperación


Se incorporó RabbitMQ como componente de infraestructura, separando su comunicación mediante una red privada y estableciendo un volumen persistente. Se actualizaron los apartados documentales para mantener consistencia con la configuración ejecutada.


### Resultados obtenidos


- Cinco contenedores en estado `healthy`.
- Tres redes configuradas y verificadas.
- Dos volúmenes persistentes disponibles.
- Validación de Docker Compose con código de salida 0.
- Puerto AMQP 5672 operativo.
- Persistencia del registro de prueba de PostgreSQL comprobada.
- Persistencia del virtual host de prueba de RabbitMQ comprobada.
- Eliminación satisfactoria de los datos temporales.
- Ocho capturas de evidencia recopiladas.
- Diez variables de entorno configuradas y archivo `.env` excluido del control de versiones.


La publicación y el consumo de eventos mediante RabbitMQ permanecen fuera del alcance funcional comprobado en estas pruebas.


### Evidencias


- **Issue:** [#62](https://github.com/Yukisan-uwo/PFC-SGRA/issues/62).
- **Capturas:** [Verificación de infraestructura](evidencias/E2/ejecucion/).
- `docker-compose.yml`
- `.env.example`
- `README.md`
- `docs/secciones/e2-contenerizacion.tex`
- `docs/secciones/e2/evidencias-ejecucion.tex`


### Tiempo dedicado


3 horas.


## 5 de diciembre de 2026 — Verificación de healthchecks y dependencias de arranque (issue #107)


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Revisé la correspondencia entre las variables de entorno y Docker Compose.
- Reutilicé las comprobaciones de protección de credenciales realizadas en la issue #62.
- Verifiqué las dependencias de arranque mediante la recreación de los contenedores.
- Comprobé el funcionamiento de los healthchecks.
- Actualicé el informe y el anexo de evidencias.


### Resultados obtenidos


- Diez variables de entorno configuradas.
- Archivo `.env` excluido del control de versiones.
- Dependencias de arranque respetadas.
- Cinco contenedores saludables.
- Arranque independiente de RabbitMQ comprobado.


### Evidencias


- Issue #107.
- Commit previo: `da683c7`.
- `evidencias/E2/ejecucion/08-verificacion-variables-entorno.png`
- `evidencias/E2/ejecucion/09-dependencias-arranque.png`


### Tiempo dedicado


10 minutos.


## 5 de diciembre de 2026 — Verificación de Dockerfiles multi-stage (issue #61)


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Revisé los Dockerfiles de los dos microservicios funcionales y del API Gateway.
- Realicé la construcción de las tres imágenes sin utilizar la caché de Docker.
- Verifiqué el usuario de ejecución de las imágenes.
- Preparé las plantillas Dockerfile y los archivos `.dockerignore` de Espacios, Identidad y Notificaciones.
- Documenté el estado de los microservicios planificados.
- Actualicé el informe LaTeX, el README y las evidencias.


### Resultados obtenidos


- Tres imágenes construidas correctamente.
- Código de salida 0.
- Usuario `sgra` con UID 999 en las tres imágenes.
- Seis Dockerfiles disponibles, de los cuales tres corresponden a componentes funcionales y tres a plantillas.
- Dos nuevas capturas incorporadas al informe.


Las plantillas de los microservicios planificados quedan pendientes de construcción hasta disponer de su implementación.


### Evidencias


- Issue #61.
- `evidencias/E2/ejecucion/10-construccion-imagenes.png`
- `evidencias/E2/ejecucion/11-verificacion-imagenes.png`


### Tiempo dedicado


17 minutos.


## 5 de diciembre de 2026 — Verificación de resiliencia del recorrido funcional (issue #65)


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Verifiqué el acceso autenticado mediante el API Gateway.
- Comprobé el rechazo de solicitudes sin token.
- Simulé la indisponibilidad del servicio académico.
- Verifiqué la respuesta del sistema ante el fallo.
- Restablecí el servicio académico sin reiniciar los demás componentes.
- Actualicé el apartado de resiliencia y las evidencias del informe.


### Resultados obtenidos


- Consulta autenticada: HTTP 200.
- Consulta sin token: HTTP 401.
- Servicio académico detenido: HTTP 503.
- Código de error: ACADEMICO_NO_DISPONIBLE.
- Servicio académico recuperado: HTTP 200.
- Cinco contenedores saludables al finalizar.


Se comprobó la recuperación de la comunicación sin reiniciar el servicio de refuerzos ni el API Gateway.


Los mecanismos de Circuit Breaker y reintentos automáticos permanecen como propuestas de arquitectura.


### Evidencias


- Issue #65.
- `evidencias/E2/ejecucion/12-verificacion-autenticacion.png`
- `evidencias/E2/ejecucion/13-indisponibilidad-servicio-academico.png`
- `evidencias/E2/ejecucion/14-recuperacion-servicio-academico.png`


### Tiempo dedicado


16 minutos.


## 5 de diciembre de 2026 — Validación independiente de OpenAPI (issue #106)


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Validé los contratos OpenAPI modular, interno y consolidado mediante Redocly CLI 2.87.0.
- Contrasté las nueve operaciones implementadas con las respuestas reales de la prueba de concepto.
- Verifiqué los códigos HTTP, la autenticación, las estructuras JSON y la paginación.
- Comprobé el registro multipart y la cabecera Location.
- Verifiqué las tres operaciones internas mediante un JWT de prueba.
- Actualicé el inventario de operaciones de `api/README.md`.
- Incorporé los resultados y las evidencias al informe LaTeX.


### Problemas identificados


Durante la primera consulta de asignaturas se obtuvo HTTP 403 de manera inesperada. También se identificó que el README del contrato conservaba el inventario anterior de operaciones implementadas.


### Solución y recuperación


Recreé los contenedores utilizando las imágenes actualizadas, comprobé la comunicación directa entre los servicios y repetí las consultas con un nuevo JWT.


Los resultados posteriores fueron satisfactorios. El HTTP 403 inicial no volvió a reproducirse y su causa definitiva no fue determinada.


Actualicé el inventario documental sin modificar los archivos YAML ni el código fuente.


### Resultados obtenidos


- Tres contratos OpenAPI válidos y sin errores.
- Seis operaciones externas verificadas.
- Tres operaciones internas verificadas.
- Respuestas HTTP 200, 201, 400, 401, 404 y 503 comprobadas.
- 91 operaciones documentadas: nueve implementadas y 82 planificadas.
- Siete nuevas capturas de evidencia.


La concordancia se comprobó sobre los escenarios ejecutados y mediante la revisión de las estructuras de respuesta observadas.


### Evidencias


- Issue #106.
- `evidencias/E2/ejecucion/`, capturas 15 a 21.
- `api/README.md`
- `docs/secciones/e2/openapi-validacion.tex`
- `docs/secciones/e2/evidencias-ejecucion.tex`


### Tiempo dedicado


1 hora.


## 5 de diciembre de 2026 — Verificación independiente desde un clon limpio (issue #109)


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Cloné nuevamente el repositorio para comprobar su reproducibilidad.
- Verifiqué la revisión 2aefb5e y la ausencia de cambios locales.
- Generé las credenciales siguiendo las instrucciones del README.
- Construí y desplegué los contenedores mediante un proyecto Docker independiente.
- Comprobé la autenticación y la comunicación entre los microservicios.
- Registré una solicitud individual y verifiqué su consulta.
- Comprobé la persistencia en PostgreSQL y el registro del evento en Transactional Outbox.
- Verifiqué la conservación de los datos después del reinicio.
- Documenté los resultados e incorporé las evidencias al informe.


### Resultados obtenidos


- Diez variables de entorno generadas correctamente.
- Cinco contenedores saludables.
- Tres redes y dos volúmenes independientes.
- Inicio de sesión: HTTP 200.
- Consulta académica autenticada: HTTP 200.
- Consulta sin token: HTTP 401.
- Registro de solicitud: HTTP 201.
- Consulta individual y listado: HTTP 200.
- Persistencia de la solicitud y del evento Outbox comprobada.
- Ocho nuevas capturas de evidencia.


### Problemas identificados


No se identificaron obstáculos que impidieran reproducir el recorrido funcional siguiendo el README.


La prueba se realizó en el mismo equipo anfitrión, utilizando un entorno Docker independiente, sin garantizar la ausencia de capas de construcción previamente almacenadas.


### Evidencias


- Issue #109.
- Revisión verificada: 2aefb5e.
- Proyecto Docker: sgra-qa-20261205135103.
- `evidencias/E2/ejecucion/`, capturas 22 a 29.
- `docs/secciones/e2/poc-verificacion.tex`


### Tiempo dedicado


1 hora.




## 5 de diciembre de 2026 — Consolidación del contrato OpenAPI y endpoints representativos (issue #105)


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisión e integración de las operaciones REST y los
  componentes reutilizables del contrato OpenAPI.
- Revisión de los resultados de la validación independiente
  realizada por el responsable de calidad en el issue #106.
- Consolidación de los contratos REST externos e internos.
- Reutilización de los esquemas de credenciales y token
  en la operación de autenticación.
- Incorporación de ejemplos sintéticos de solicitudes
  y respuestas compatibles con los esquemas definidos.
- Documentación de tres endpoints representativos:
  - POST `/api/v1/sesiones`.
  - POST `/api/v1/solicitudes`.
  - GET `/api/v1/solicitudes`.
- Actualización de la matriz de trazabilidad conforme
  al alcance funcional vigente de la prueba de concepto.
- Actualización de los archivos README del contrato
  externo e interno.
- Revisión de la concordancia entre los contratos YAML,
  los ejemplos y la documentación LaTeX.
- Regeneración del contrato consolidado y del PDF
  acumulativo del informe.


### Decisiones y acuerdos


- Seleccionar tres operaciones pertenecientes al
  recorrido funcional implementado: autenticación,
  registro y consulta de solicitudes.
- Utilizar ejemplos sintéticos sin exponer
  credenciales ni tokens reales.
- Mantener diferenciadas las operaciones
  planificadas e implementadas.
- Conservar los resultados históricos y las
  evidencias aportadas por los demás integrantes.
- No considerar el despliegue de RabbitMQ como
  evidencia de publicación y consumo de eventos.
- Mantener la verificación integral de cobertura
  como actividad correspondiente al issue #69.


### Problemas y comportamientos observados


La matriz de trazabilidad conservaba el inventario
anterior de dos operaciones implementadas, mientras
que el recorrido funcional actualizado incorpora
nueve operaciones externas e internas.


También se identificaron ejemplos incompletos en
las operaciones seleccionadas y referencias
documentales correspondientes a etapas anteriores
de la integración del contrato.


### Solución y recuperación


Se actualizaron los conteos globales y los estados
individuales de las operaciones de la matriz,
considerando las evidencias de implementación
y validación aportadas por los responsables
de desarrollo y calidad.


Se reutilizaron los componentes existentes y se
completaron los ejemplos necesarios para explicar
los tres endpoints representativos, manteniendo
concordancia entre OpenAPI y el informe.


Se diferenció la persistencia del evento
SolicitudRegistrada mediante Transactional Outbox
de su publicación, consumo y posterior envío de
notificaciones, funcionalidades que todavía no
forman parte del recorrido comprobado.


### Resultados obtenidos


- 91 operaciones REST documentadas.
- 70 operaciones externas y 21 internas.
- Nueve operaciones implementadas y comprobadas
  según las evidencias existentes.
- 82 operaciones planificadas.
- 202 componentes reutilizables.
- 21 identificadores de requisitos relacionados
  mediante la matriz de trazabilidad.
- Ocho mensajes asíncronos documentados.
- Tres endpoints representativos explicados
  en el informe.


Mediante las herramientas de validación se reportaron
los siguientes resultados:


- Seis comandos de Redocly CLI 2.87.0 ejecutados
  satisfactoriamente.
- 15 archivos YAML sin claves duplicadas.
- 2516 referencias resueltas.
- 246 comprobaciones de ejemplos y valores de consulta.
- Cinco bloques de ejemplos LaTeX concordantes
  con el contrato OpenAPI.
- Compilación del informe de 222 páginas, sin citas
  ni referencias indefinidas.


Las comprobaciones estructurales no acreditan
la ejecución de las operaciones planificadas.


### Estado de las actividades


Consolidación del contrato y documentación de los
tres endpoints representativos completadas.


El cierre definitivo del issue queda sujeto a
la revisión integral de cobertura correspondiente
al #69.


### Evidencias


- **Issue:** [#105](https://github.com/Yukisan-uwo/PFC-SGRA/issues/105).
- **Commit:** [`4e5012d`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/4e5012d3553b982c866e473c5aceb5caaab88be4).
- **Validación independiente:** [#106](https://github.com/Yukisan-uwo/PFC-SGRA/issues/106).
- `api/openapi.yaml`
- `api/paths/identidad.yaml`
- `api/paths/refuerzos.yaml`
- `api/README.md`
- `api/internal/README.md`
- `docs/secciones/e2/openapi-diseno.tex`
- `docs/secciones/e2/openapi-dominios.tex`
- `docs/secciones/e2-trazabilidad.tex`
- `docs/secciones/e2-openapi.tex`
- `docs/main.pdf`



### Tiempo dedicado


1 hora.




## 5 de diciembre de 2026 — Verificación final de cobertura, consolidación del API y actualización de anexos (issues #69, #105 y #119)


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisión bidireccional de la matriz de trazabilidad
  entre requisitos funcionales, microservicios,
  operaciones REST y mensajes asíncronos.
- Identificación de inconsistencias semánticas
  en los requisitos RF08 y RF15.
- Armonización de los contratos OpenAPI y de
  la documentación de comunicación asíncrona.
- Revisión de la cobertura de los veinte requisitos
  funcionales individuales.
- Verificación final de los tres endpoints
  representativos correspondientes al issue #105.
- Justificación de los microservicios de negocio
  y los componentes transversales de infraestructura.
- Consolidación de los anexos históricos y actuales.
- Incorporación del instrumento completo de
  encuesta estudiantil.
- Organización de los instrumentos, registros
  y evidencias de las entrevistas docentes.
- Incorporación de referencias a las fotografías
  originales y respaldos del levantamiento actual.
- Actualización de las referencias cruzadas
  entre contexto, requisitos y anexos.
- Regeneración del informe acumulativo.


### Decisiones y acuerdos


- Conservar los requisitos funcionales vigentes.
- Reutilizar los comandos, eventos y modelos
  existentes siempre que resulten suficientes.
- Diferenciar la cobertura de diseño de la
  implementación funcional comprobada.
- Mantener identificadas las dependencias
  externas y las limitaciones pendientes.
- Conservar las evidencias históricas de 2025,
  diferenciándolas del levantamiento actual.
- Evitar duplicaciones de gráficos, instrumentos
  y archivos de evidencia.


### Problemas y comportamientos observados


Durante la verificación de cobertura se identificó
que el flujo de reprogramación de RF08 no distinguía
suficientemente entre una reserva efectiva y una
solicitud de reserva todavía pendiente.


También se identificó que las operaciones de consulta
no representaban explícitamente la confirmación
pendiente del horario vigente exigida por RF15.


En la revisión documental se encontró una sección
redundante en los anexos, así como instrumentos y
evidencias del levantamiento actual que todavía
no estaban incorporados explícitamente al informe.


### Solución y recuperación


Para RF08 se precisó el uso de CMD01 y CMD02,
diferenciando la revalidación de una reserva
efectiva de la invalidación y sustitución de
una solicitud pendiente.


La solución conserva los identificadores de solicitud
de reserva y las versiones de programación para
evitar que resultados obsoletos afecten al horario
vigente.


Para RF15 se incorporaron los campos
participacionPropia y confirmacionPendiente
en el modelo DetalleSolicitudRefuerzo.


Se mantuvo la separación entre las respuestas
individuales, la confirmación general del horario
y la disponibilidad de espacio físico.


Estos ajustes corresponden al diseño de las
funcionalidades planificadas y no modifican
el código de la prueba de concepto.


Respecto a los anexos, se eliminó la sección
redundante y se reorganizaron las evidencias
en cuatro apartados.


Se incorporó el cuestionario aplicado a los
estudiantes, los registros de las entrevistas
docentes, las referencias a sus respaldos
y las evidencias de validación disponibles.


### Resultados obtenidos


- 21 identificadores de requisitos, incluido
  RF13 como agrupador.
- 20 requisitos funcionales individuales evaluados.
- Cinco microservicios de negocio justificados.
- 91 operaciones REST documentadas:
  - 70 externas.
  - 21 internas.
  - Nueve implementadas y comprobadas según
    las evidencias existentes.
  - 82 planificadas.
- 202 componentes reutilizables.
- Ocho mensajes asíncronos documentados.
- Tres endpoints representativos consolidados.
- Matriz de trazabilidad actualizada.
- Corrección documental de las brechas de
  diseño correspondientes a RF08 y RF15.
- Cuatro anexos organizados.
- Instrumento de encuesta de quince preguntas
  incorporado al informe.
- Catorce respuestas estudiantiles anonimizadas.
- Dos entrevistas docentes actuales documentadas.


### Validaciones


Durante las comprobaciones asistidas del contrato
se reportaron los siguientes resultados:


- Seis comandos de Redocly CLI 2.87.0
  ejecutados satisfactoriamente.
- 15 archivos YAML sin claves duplicadas.
- 2518 referencias resueltas.
- 247 comprobaciones de ejemplos y valores
  de consulta.
- Correspondencia bidireccional de la matriz.
- Conservación de las nueve operaciones
  implementadas.
- Validación satisfactoria de git diff --check.
- Compilación del informe mediante pdfLaTeX
  y Biber.


Las comprobaciones semánticas y estructurales
no constituyen nuevas pruebas funcionales
de los flujos planificados.


### Limitaciones y seguimiento


Se mantienen como aspectos pendientes la
confirmación de la cobertura real del SGA,
la zona horaria institucional, la ejecución
de respaldos y restauraciones, y la ampliación
de la autenticación entre servicios.


Las precisiones de diseño de RF08 y RF15
deben mantenerse coordinadas con los responsables
de arquitectura, desarrollo y calidad.


Asimismo, queda por confirmar la disponibilidad
de los respaldos de consentimiento correspondientes
al levantamiento docente y el alcance autorizado
de difusión de los archivos originales.


### Estado de las actividades


- #69: cerrado.
- #105: cerrado.
- #119: en proceso de integración final.


### Evidencias


- **Issue cerrado:** [#69](https://github.com/Yukisan-uwo/PFC-SGRA/issues/69).
- **Issue cerrado:** [#105](https://github.com/Yukisan-uwo/PFC-SGRA/issues/105).
- **Avance:** [#119](https://github.com/Yukisan-uwo/PFC-SGRA/issues/119).
- **Commit:** [`cb2f67c`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/cb2f67c515cfa1436f0b824989fe6847abc57d02).
- `api/components/schemas.yaml`
- `api/paths/refuerzos.yaml`
- `api/openapi.yaml`
- `api/README.md`
- `docs/main.tex`
- `docs/secciones/09-comunicacion.tex`
- `docs/secciones/e2-trazabilidad.tex`
- `docs/secciones/e2/openapi-dominios.tex`
- `docs/secciones/18-evidencias.tex`
- `docs/secciones/19-transcripciones.tex`
- `docs/secciones/e2-levantamiento.tex`
- `docs/secciones/e2/contexto-estudiantes.tex`
- `docs/secciones/e2/contexto-docentes.tex`
- `docs/secciones/e2/validacion-requisitos.tex`
- `docs/main.pdf`



### Tiempo dedicado


1 hora.


## 5 de diciembre de 2026 — Correcciones finales de desarrollo (issues #75, #104 y #121)


**Integrante participante:** Khriz Coronel.


### Actividades realizadas


- Actualicé el ADR-004 conforme al alcance implementado y las pruebas independientes.
- Identifiqué y corregí el tratamiento de solicitudes de autenticación inválidas.
- Diferencié las respuestas HTTP 400 y 401 en el controlador de autenticación.
- Reconstruí la imagen del Gateway y repetí las pruebas negativas.
- Comprobé el inicio de sesión válido y el acceso a las operaciones protegidas.
- Actualicé los códigos de error y regeneré el contrato OpenAPI.
- Actualicé la documentación de seguridad y el registro de cambios.


### Resultados obtenidos


- Cuatro escenarios de entrada inválida respondieron HTTP 400.
- Las credenciales incorrectas conservaron HTTP 401.
- Inicio de sesión válido: HTTP 200.
- Consulta autenticada: HTTP 200.
- Consulta sin token: HTTP 401.
- Validación satisfactoria de los tres contratos OpenAPI.


### Problemas identificados y resueltos


- Variable de RabbitMQ ausente en la configuración local.
- Desactualización de las credenciales persistidas del broker.
- Tratamiento incorrecto de entradas inválidas durante el inicio de sesión.
- Activación del límite de intentos de autenticación durante las pruebas.
- Respuesta HTTP 504 transitoria, seguida de una consulta satisfactoria HTTP 200.


### Evidencias


- `evidencias/E2/gateway/`, capturas 32 a 35.
- `gateway/src/main/java/com/sgra/gateway/AuthController.java`.
- `api/components/responses.yaml`.
- `api/paths/identidad.yaml`.
- `docs/adr/ADR-004-mecanismos-comunicacion.md`.


### Tiempo dedicado


1 hora.


## 5 de diciembre de 2026 — Revisión final de coherencia técnica de E2 (issues #76, #80 y #121)


**Integrante participante:** Khriz Coronel.


### Actividades realizadas


- Revisé la correspondencia entre el Gateway, el contrato OpenAPI, la arquitectura y la implementación de los microservicios.
- Completé la distribución de las rutas externas implementadas y planificadas.
- Actualicé la documentación de manejo de errores conforme al comportamiento del Gateway.
- Diferencié los resultados iniciales de cuatro contenedores de la verificación definitiva de cinco contenedores saludables.
- Incorporé referencias específicas a las evidencias de verificación independiente.
- Actualicé los enlaces a commits e issues de mis aportes individuales.
- Comprobé nuevamente la autenticación y la validez de los contratos OpenAPI.
- Actualicé la evidencia de visualización del contrato completo en Swagger.


### Resultados obtenidos


- Concordancia documental de las seis operaciones externas y tres internas implementadas.
- Identificación de las 82 operaciones que permanecen planificadas.
- Diferenciación entre RabbitMQ como infraestructura operativa y la publicación y consumo de eventos pendientes.
- Cierre de la issue #76 mediante el commit e3217f7.
- Actualización de las evidencias correspondientes a la revisión final.


### Observaciones y correcciones


Se identificaron referencias documentales correspondientes a estados anteriores del proyecto y evidencias de OpenAPI que no representaban el contrato definitivo.


Se actualizaron los apartados correspondientes sin ampliar el alcance funcional de E2 ni atribuir pruebas realizadas por otros integrantes.


### Evidencias


- `docs/secciones/e2-gateway.tex`.
- `docs/secciones/e2/poc-implementacion.tex`.
- `docs/secciones/e2/aportes-khriz.tex`.
- `docs/secciones/e2/cambios-khriz.tex`.
- `evidencias/E2/gateway/`, capturas 34, 35 y 36.
- Commit `e3217f7`.


### Pendientes de coordinación


- Grabación del video de presentación.
- Verificación de acceso al video.
- Integración y cierre grupal de las issues #80, #85 y #121.


### Tiempo dedicado


20 minutos.


## 5 de diciembre de 2026 — Revisión documental, aportes individuales y declaración de IA


**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.


### Actividades realizadas


- Revisión general de la coherencia del repositorio
  respecto de la rúbrica y los criterios de aceptación
  de los issues de E2.
- Identificación y distribución de observaciones
  documentales y técnicas según las responsabilidades
  de cada integrante.
- Actualización del resumen ejecutivo conforme a la
  arquitectura vigente y al alcance de la prueba
  de concepto.
- Incorporación del registro individual de cambios
  respecto de E1.
- Consolidación de los aportes individuales de E2.
- Identificación de commits significativos e issues
  asociados a las actividades realizadas.
- Elaboración de la declaración individual del uso
  de herramientas de inteligencia artificial.
- Integración de los apartados actualizados en el
  informe acumulativo.


### Problemas y comportamientos observados


El resumen ejecutivo todavía describía principalmente
la arquitectura y los resultados correspondientes
a E1.


El registro individual de cambios, los aportes de E2
y la declaración de uso de IA permanecían pendientes
de completar.


También se identificaron inconsistencias documentales
y evidencias pendientes correspondientes a otros
responsables del proyecto.


### Solución y recuperación


Se actualizó el resumen ejecutivo para representar
la arquitectura de cinco microservicios, el contrato
OpenAPI consolidado y el alcance funcional comprobado
de la prueba de concepto.


Se incorporaron las modificaciones relevantes
respecto de E1, indicando su origen, justificación
y relación con las decisiones arquitectónicas.


Para los aportes individuales se consultó el historial
de GitHub y se seleccionaron commits representativos
de las actividades de planificación, levantamiento,
bibliografía, contratos OpenAPI, trazabilidad e
integración documental.


Se documentaron las herramientas de IA utilizadas,
diferenciando la búsqueda bibliográfica, la revisión,
la generación de contenido, la modificación directa
de archivos y las comprobaciones asistidas.


### Resultados obtenidos


- Resumen ejecutivo actualizado.
- Nueve registros individuales de cambios respecto de E1.
- Diecisiete commits representativos vinculados
  con los aportes individuales.
- Veintidós issues asignados de E2, de los cuales
  dieciséis se encontraban cerrados al momento
  de la consulta.
- Actividad registrada durante cuatro días distintos:
  2, 3, 4 y 5 de diciembre de 2026.
- Contribución individual del #80 incorporada.
- Declaración individual del #85 incorporada.
- Observaciones de coherencia identificadas para
  su atención mediante los issues #119 y #121.


### Estado de las actividades


- #80: contribución individual completada.
- #85: declaración individual completada.
- #113: en proceso de verificación final.
- #119: en proceso de integración final.
- #121: observaciones identificadas y distribuidas
  según las responsabilidades del equipo.


### Evidencias


- `docs/secciones/02-resumen.tex`
- `docs/secciones/e2/cambios-belinda.tex`
- `docs/secciones/e2/aportes-belinda.tex`
- `docs/secciones/e2/ia-belinda.tex`
- `docs/main.pdf`


**Commits:**


- [`970434b`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/970434b1fc0cb9498bae1da778b843eca587014c):
  Actualización del resumen ejecutivo y registro
  de cambios respecto de E1.
- [`fd89518`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/fd89518a3b9e6a380391c03a6d90d3c8d6fc5d94):
  Registro de aportes individuales y declaración
  de uso de IA de Belinda en E2.


### Tiempo dedicado


30 min.


## 5 de diciembre de 2026 — Revisión de riesgos, resiliencia y contenerización de E2


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Revisé los cambios finales incorporados por el responsable de desarrollo.
- Actualicé el análisis de los doce riesgos técnicos conforme a las evidencias obtenidas durante E2.
- Diferencié las medidas de mitigación comprobadas de aquellas previstas para las siguientes etapas.
- Actualicé el ADR-005 en Markdown y LaTeX conforme a la configuración definitiva de Docker Compose.
- Contrasté los tiempos de espera documentados con la configuración del Gateway y del cliente académico.
- Actualicé el registro de cambios respecto de E1.
- Comuniqué a los responsables de arquitectura y documentación las observaciones identificadas durante la revisión.


### Decisiones y acuerdos


El equipo confirmó la aceptación del ADR-005, correspondiente a la estrategia de contenerización del SGRA.


Se mantiene el alcance funcional de E2 con dos microservicios implementados, un API Gateway, PostgreSQL y RabbitMQ.


### Resultados


Se armonizó la documentación con las comprobaciones de infraestructura, autenticación, persistencia, aislamiento de datos y recuperación ante fallos.


Se conservaron los resultados iniciales como antecedentes y se identificaron las limitaciones de la prueba de concepto, sin atribuir funcionalidades que todavía no se encuentran implementadas.


### Archivos modificados


- `docs/secciones/12-riesgos.tex`.
- `docs/adr/ADR-005-contenerizacion.md`.
- `docs/secciones/e2/adr-005.tex`.
- `docs/secciones/e2-resiliencia.tex`.
- `docs/secciones/e2/cambios-mario.tex`.


### Issues relacionadas


- #65: Resiliencia.
- #72: Riesgos técnicos.
- #108: ADR de contenerización.
- #120: Revisión final de calidad.
- #121: Correcciones finales.


### Tiempo dedicado


2 horas.


## 5 de diciembre de 2026 — Validación final de requisitos y levantamiento (issues #96 y #37)


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Revisé los resultados de las 14 encuestas estudiantiles y las dos entrevistas docentes.
- Contrasté las necesidades identificadas con los requisitos funcionales y no funcionales de E1.
- Verifiqué las decisiones adoptadas sobre las once propuestas derivadas del levantamiento.
- Revisé las precisiones de RF08 y RF15 y su correspondencia con OpenAPI, la arquitectura y la matriz de trazabilidad.
- Diferencié los requisitos comprobados mediante la prueba de concepto de aquellos que permanecen planificados.
- Actualicé el apartado de validación de requisitos y compilé el informe LaTeX.


### Resultados obtenidos


Se conservaron los quince requisitos funcionales, las seis obligaciones específicas de RF13 y los seis requisitos no funcionales.


Se confirmó la incorporación de cinco propuestas estudiantiles mediante ajustes a los requisitos existentes, sin ampliar el alcance del proyecto.


Las precisiones sobre reprogramación, reservas, participación individual y privacidad mantienen concordancia con los contratos y las decisiones arquitectónicas de E2.


### Archivos modificados


- `docs/secciones/e2/validacion-requisitos.tex`.
- `docs/main.pdf`.
- `BITACORA.md`.


### Tiempo dedicado


15 minutos.


## 5 de diciembre de 2026 — Verificación bibliográfica final de E2 (issue #112)


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Comparé el archivo bibliográfico de E1 con la versión final de E2.
- Comprobé las referencias generadas mediante Biber.
- Revisé los DOI y los resultados de indexación.
- Identifiqué la referencia registrada que no aparece en el informe compilado.
- Diferencié las publicaciones recientes de las fuentes históricas y normativas.
- Actualicé el registro de verificación bibliográfica.


### Resultados obtenidos


- 75 referencias compiladas.
- 39 referencias nuevas incorporadas al informe.
- 29 artículos de revista.
- 12 artículos indexados comprobados.
- Cero identificadores duplicados.
- Biber sin advertencias ni errores.


Se comprobó el cumplimiento de los mínimos bibliográficos establecidos para E2.


### Evidencias


- `evidencias/E2/bibliografia/verificacion-referencias.md`.
- `evidencias/E2/bibliografia/01-verificacion-bibliografia-final.png`.
- `docs/referencias/referencias.bib`.


### Tiempo dedicado


20 minutos.


## 5 de diciembre de 2026 — Consolidación de aportes individuales y declaración de IA (issues #80 y #85)


**Integrante participante:** Mario Zambrano.


### Actividades realizadas


- Revisé mi historial de commits correspondientes a E2.
- Diferencié las contribuciones del PFC de las actividades individuales complementarias.
- Consolidé los aportes realizados como responsable de calidad.
- Incorporé los enlaces a commits e issues relacionados.
- Actualicé mi declaración individual de uso de inteligencia artificial, incluyendo su finalidad, alcance y procedimientos de verificación.


### Resultados obtenidos


Se identificaron 27 commits correspondientes al PFC E2, distribuidos durante cuatro días de trabajo.
Se seleccionaron 17 commits representativos para respaldar los aportes individuales registrados en el informe.
Se completaron los apartados individuales correspondientes a las issues #80 y #85.


### Archivos modificados


- `docs/secciones/e2/aportes-mario.tex`.
- `docs/secciones/e2/ia-mario.tex`.
- `docs/main.pdf`.


### Tiempo dedicado


15 minutos.


## 5 de diciembre de 2026 — Consolidación de la contribución arquitectónica y cierre documental de E2 (issues #73, #80, #85, #88 y #121)


**Integrante participante:** Bryan Lombeida.


### Actividades realizadas


- Revisé la coherencia entre el README, los ADR-003, ADR-004 y ADR-005, las secciones de arquitectura, comunicación y CAP/PACELC, y el estado real de la prueba de concepto.
- Actualicé la justificación de E2 para distinguir la arquitectura objetivo de cinco microservicios, la prueba de concepto implementada con MS01 y MS05 y las funcionalidades pendientes.
- Alineé las referencias a la comunicación síncrona y asíncrona con el ADR-004 aceptado, sin declarar implementada la publicación ni el consumo de mensajes por RabbitMQ.
- Incorporé la distinción entre propiedades diseñadas y garantías comprobadas en el análisis CAP/PACELC.
- Completé el registro individual de cambios, los aportes verificables y la declaración de uso de IA.
- Confirmé con el equipo la aceptación del ADR-003 y actualicé su estado en el registro Markdown y en el resumen LaTeX del informe. También quité las referencias que lo presentaban como propuesto o pendiente de ratificación en la justificación y en la arquitectura.
- Agregar las tres imágenes de las sesiones de diseño y las incorporé a `docs/secciones/e2/evidencias-diseno.tex`: la sesión del 2 de diciembre de 2026, la sesión del 3 de diciembre de 2026 y el bosquejo hecho a mano, que anteriormente me olvide subir.
- Registré en la bitácora las sesiones de diseño con sus participantes, decisiones y evidencias.
- Reescribí la justificación de E2 con un lenguaje más directo, párrafos cortos y una lista simple de los cinco microservicios.
- Simplifiqué la subsección de diseño y comprobación del análisis CAP/PACELC y el resumen del ADR-003 para evitar repeticiones y lenguaje excesivamente técnico.
- Agregué el registro de la evidencia de diseño en el archivo de cambios individuales y en la lista de issues de los aportes.


### Resultados obtenidos


- Coherencia documental entre la justificación, la arquitectura, la comunicación, el análisis CAP/PACELC y los ADR.
- Corrección de referencias que describían como pendientes capacidades ya integradas y de textos que presentaban la prueba de concepto como una consulta limitada de asignaturas.
- Aportes individuales enlazados con commits e issues verificables, sin atribuir la integración posterior del Gateway ni las comprobaciones de infraestructura a otros responsables.
- El ADR-003 queda en estado **Aceptado por el equipo**, con fecha 5 de diciembre de 2026.
- Las evidencias de diseño quedan incorporadas al informe: dos capturas de sesión con integrantes y fecha visibles, y el bosquejo original a mano.
- La justificación, el análisis CAP/PACELC y el resumen del ADR-003 son más claros y directos, sin cambiar el alcance ni las decisiones técnicas.
- La bitácora relaciona las sesiones del 2 y 3 de diciembre con la descomposición en microservicios y con las evidencias conservadas.


### Observaciones y correcciones


El ADR-003 se actualizó a Aceptado por confirmación del equipo; el ADR-004 conserva su estado Aceptado. No se modificó código Java, Docker Compose, la configuración de RabbitMQ, la persistencia ni el alcance funcional del SGRA.


Las capturas de sesión corresponden a reuniones virtuales. Conservan los nombres de los participantes y la fecha del sistema, y no se recortaron ni alteraron. Si la rúbrica exigiera fotografías presenciales, habría que reemplazarlas; para el registro actual se documentan como evidencias de las sesiones virtuales.


### Verificación realizada


- Compilación del informe con pdfLaTeX y Biber: tres pasadas sin errores.
- Sin referencias indefinidas ni figuras faltantes; las tres imágenes se cargan correctamente.
- Informe compilado de 243 páginas.
- Conteos de OpenAPI comprobados: 6 implementadas y 64 planificadas en el contrato externo; 3 implementadas y 18 planificadas en el interno; 9 y 82 en total.


### Evidencias


- `docs/secciones/07-justificacion.tex`.
- `docs/secciones/08-arquitectura.tex`.
- `docs/secciones/09-comunicacion.tex`.
- `docs/secciones/10-cap-pacelc.tex`.
- `docs/adr/ADR-003-descomposicion-microservicios.md`, `ADR-004-mecanismos-comunicacion.md` y `ADR-005-contenerizacion.md`.
- `docs/secciones/e2/adr-003.tex` y `docs/secciones/e2/evidencias-diseno.tex`.
- `docs/secciones/e2/cambios-bryan.tex`, `aportes-bryan.tex` e `ia-bryan.tex`.
- `evidencias/sesiones de diseño/E2/bosquejo-discusion.png`.
- `evidencias/sesiones de diseño/E2/bosquejo-final.png`.
- `evidencias/sesiones de diseño/E2/bosquejo-mano.png`.


### Tiempo dedicado

4 horas.


## 5 de diciembre de 2026 — Normalización de la bitácora y verificación de continuidad de los aportes (issue #113)

**Integrante participante:** TOAQUIZA ZAMBRANO BELINDA BETZABETH.

### Actividades realizadas

- Revisé los registros individuales correspondientes a E2.
- Identifiqué diferencias de formato entre mis registros y los de los demás integrantes.
- Normalicé los encabezados, subtítulos, identificación de participante y estructura de mis registros.
- Revisé el historial de commits de los cuatro integrantes.
- Identifiqué commits significativos asociados a las actividades de E2.
- Comprobé los issues asignados y cerrados por cada integrante.
- Verifiqué los días de actividad del repositorio.

### Problemas y comportamientos observados

Algunos de mis registros presentaban diferencias en los niveles de encabezado, formato de fecha, organización de los apartados y ubicación del tiempo dedicado.

### Solución y recuperación

Se unificó la presentación de los registros conforme al formato predominante de la bitácora, eliminando el campo redundante de rol y ajustando la estructura de los apartados.

Se mantuvieron los registros históricos y las contribuciones de los demás integrantes. La normalización se limitó a aspectos de formato, sin buscar modificar la redacción ni los resultados registrados.

### Resultados obtenidos

- Normalización del formato de los registros individuales de E2.
- Existencia de registros correspondientes a los cuatro integrantes.
- Actividad del repositorio durante los días 2, 3, 4 y 5 de diciembre de 2026.
- Identificación de al menos cuatro commits significativos por integrante.
- Comprobación de issues asignados y cerrados por los cuatro integrantes.
- Cierre del issue #113.

La siguiente tabla recoge los resultados obtenidos durante la verificación:

| Integrante | Días de actividad | Issues cerrados de E2 | Mínimo de commits significativos |
| --- | ---: | ---: | --- |
| Belinda Toaquiza | 4 | 18 | Cumple |
| Bryan Lombeida | 4 | 16 | Cumple |
| Mario Zambrano | 4 | 17 | Cumple |
| Khriz Coronel | 3 | 13 | Cumple |

Los issues compartidos pueden contabilizarse para más de un integrante. El criterio de cuatro días de actividad corresponde al repositorio en conjunto.

### Evidencias

- **Commit:** [`a9f9b37`](https://github.com/Yukisan-uwo/PFC-SGRA/commit/a9f9b373fd37c69a413d021d657492c1d85fca9b).
- **Issue:** [#113 — Mantener la bitácora y verificar la continuidad de los aportes](https://github.com/Yukisan-uwo/PFC-SGRA/issues/113).
- **Archivo modificado:** `BITACORA.md`.
- **Historial:** [Commits de la rama main](https://github.com/Yukisan-uwo/PFC-SGRA/commits/main/).
- **Planificación:** [GitHub Projects — E2](https://github.com/users/Yukisan-uwo/projects/1/views/6).


### Tiempo dedicado

30 min.

## 5 de diciembre de 2026 — Verificación integral de calidad de E2 (issues #120, #121 y #117)

**Integrante participante:** Mario Zambrano.

### Actividades realizadas

- Realicé una clonación independiente del repositorio correspondiente al commit dc5c5df.
- Regeneré el informe acumulativo mediante pdfLaTeX y Biber.
- Revisé los registros de compilación e identifiqué desbordamientos de contenido.
- Comuniqué las observaciones de presentación a la responsable de documentación.
- Validé los tres contratos OpenAPI mediante Redocly CLI.
- Revisé los archivos sensibles y los patrones de credenciales en la versión actual y el historial accesible del repositorio.
- Comprobé las evidencias de diseño incorporadas por Bryan y los enlaces de los aportes individuales.
- Consolidé los resultados y las observaciones en el registro de verificación final.

### Resultados obtenidos

- Informe regenerado correctamente con 250 páginas.
- Tres contratos OpenAPI validados sin errores.
- Sin coincidencias con los patrones de secretos examinados.
- 56 enlaces a commits individuales comprobados.
- Cinco evidencias adicionales de verificación.
- Observaciones finales registradas y asignadas a sus responsables.

### Evidencias

- `evidencias/E2/verificacion-final/`.
- `evidencias/E2/verificacion-final/registro-verificacion-final.md`.

### Tiempo dedicado

45 minutos.

## 5 de diciembre de 2026 — Revalidación del informe y preparación del cierre de E2

**Integrante participante:** Mario Zambrano.

### Actividades realizadas

- Revisé las correcciones de maquetación incorporadas por la responsable de documentación.
- Actualicé el clon independiente a la revisión fb743da.
- Regeneré el informe acumulativo mediante pdfLaTeX y Biber.
- Comprobé la ausencia de desbordamientos y errores en los registros de compilación.
- Actualicé el registro de verificación final y resolví la observación OBS-07.
- Realicé la entrega de la carátula correspondiente a E2 mediante el SGA.

### Resultados obtenidos

- Informe regenerado de 250 páginas.
- Sin desbordamientos horizontales ni verticales detectados.
- Sin referencias indefinidas ni advertencias de Biber.
- Correcciones de presentación verificadas.
- Carátula entregada en el SGA.

### Evidencias

- `evidencias/E2/verificacion-final/06-verificacion-pdf-corregido.png`.
- `evidencias/E2/verificacion-final/registro-verificacion-final.md`.

### Tiempo dedicado

30 minutos.

## 5 de diciembre de 2026 — Verificación audiovisual y cierre de E2 (issues #115, #116, #120, #121 y #117)

**Integrante participante:** Mario Zambrano.

### Actividades realizadas

- Preparé el entorno de demostración mediante Docker Compose.
- Comprobé el funcionamiento de los cinco contenedores.
- Verifiqué la autenticación mediante JWT y las respuestas HTTP 200, 201 y 401.
- Presenté la demostración funcional correspondiente al líder de desarrollo debido a su ausencia en la grabación.
- Expliqué las actividades y resultados de mi responsabilidad de calidad.
- Participé en la grabación y revisé el video publicado.
- Comprobé su duración, accesibilidad y ausencia de credenciales visibles.
- Incorporé el enlace del video al README.
- Actualicé el registro integral de verificación final.

### Resultados obtenidos

- Video publicado con una duración de 6 minutos y 51 segundos.
- Demostración funcional incluida.
- Enlace disponible mediante YouTube.
- Salvedad de participación individual registrada.
- Revisión técnica y documental finalizada.

### Evidencias

- [Video de presentación de E2](https://youtu.be/DcqLFKOAKD8).
- `README.md`.
- `evidencias/E2/verificacion-final/07-video-publicado.png`.
- `evidencias/E2/verificacion-final/registro-verificacion-final.md`.

### Tiempo dedicado

1 hora.

