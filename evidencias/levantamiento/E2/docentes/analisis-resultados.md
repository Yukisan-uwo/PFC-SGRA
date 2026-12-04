# Análisis de resultados de la entrevista docente — SGRA E2

## 1. Contexto y alcance

| Campo | Descripción |
|---|---|
| Proyecto | Sistema de Gestión de Refuerzo Académico (SGRA) |
| Actividad | L01.2 — Issue #95 |
| Fuente primaria | [Registro de entrevista ENT-E2-D01](entrevista-docente-01.md) |
| Fecha de entrevista | 4 de diciembre de 2026 |
| Modalidad | Presencial |
| Participantes | Un docente (D01) |
| Responsable del análisis | Arquitecto del equipo SGRA |

El análisis identifica necesidades y restricciones del dominio a partir de las ocho respuestas registradas. Se contrasta la información con los requisitos funcionales del PFC y con la descomposición y propiedad de datos definidas en los issues #101 y #103. Los resultados representan la perspectiva de un participante y no se generalizan al conjunto de docentes de la institución.

## 2. Proceso actual de gestión de refuerzos

De acuerdo con las respuestas P01, P04 y P05, las solicitudes se reciben principalmente por WhatsApp o de forma verbal. El docente registra la información en un cuaderno o en Excel, revisa su disponibilidad y coordina con el estudiante. Para los espacios físicos, el estudiante consulta las aulas libres con coordinación o secretaría, y el docente confirma el lugar y la hora. Los cambios y cancelaciones se comunican por el mismo canal.

El proceso depende de actividades manuales y de la coordinación entre distintos actores. La dispersión de la información y las dificultades para comprobar horarios y espacios favorecen la aparición de conflictos y duplicidades.

## 3. Sistematización de hallazgos

| ID | Hallazgo | Fuente | Necesidad identificada |
|---|---|---|---|
| H01 | Las solicitudes se reciben por WhatsApp o verbalmente. | P01 | Disponer de un canal digital para registrar y consultar solicitudes. |
| H02 | La información se registra en cuadernos o Excel. | P01 | Conservar información accesible y trazable desde el SGRA. |
| H03 | Se presentan cruces de horarios. | P02 | Consultar y validar la disponibilidad al programar sesiones. |
| H04 | En ocasiones no existen aulas disponibles. | P02 | Comprobar la disponibilidad de espacios físicos. |
| H05 | Las solicitudes pueden duplicarse. | P02 | Definir criterios de identificación y prevención de duplicidades. |
| H06 | Los cambios de última hora dificultan la coordinación. | P02, P05 | Gestionar reprogramaciones y cancelaciones y comunicar sus efectos. |
| H07 | El docente necesita identificar al estudiante, curso, tema y tipo de refuerzo. | P03 | Disponer de información suficiente para evaluar la solicitud. |
| H08 | La búsqueda de aulas requiere coordinación con secretaría o coordinación académica. | P04 | Formalizar la consulta y asignación de espacios. |
| H09 | Los cambios se comunican por el mismo canal de coordinación. | P05 | Mantener informados a los participantes. |
| H10 | Se requiere registrar asistencia, inasistencia, tema, resultados, recomendaciones y observaciones. | P06 | Conservar el historial y los resultados de las sesiones. |
| H11 | Se consideran indispensables las solicitudes en línea, disponibilidad, programación, espacios, avisos y registro de resultados. | P07 | Integrar estas capacidades en el flujo de gestión. |
| H12 | Gestionar una solicitud normalmente requiere entre 20 y 30 minutos. | P08 | Reducir el esfuerzo de coordinación manual. |
| H13 | La gestión con reprogramaciones o varios participantes puede requerir 45 minutos o más. | P08 | Facilitar el tratamiento de cambios y casos complejos. |

## 4. Restricciones y reglas de negocio derivadas

Las siguientes reglas son propuestas de análisis sustentadas en los hallazgos y contrastadas con el alcance del PFC. No se atribuyen al docente como decisiones técnicas ni sustituyen la validación de los criterios específicos con el equipo.

| ID | Regla o restricción derivada | Hallazgos | Requisitos relacionados | Responsable arquitectónico |
|---|---|---|---|---|
| RN01 | Una solicitud debe contener la información necesaria para identificar al estudiante, el contexto académico, el tema y el tipo de refuerzo. | H07 | RF01, RF06 | MS01, con apoyo de MS05 |
| RN02 | La programación y reprogramación deben considerar la disponibilidad y evitar los conflictos de horario definidos por el dominio. | H03, H11 | RF07, RF08 | MS01, con apoyo de MS05 |
| RN03 | Una programación presencial requiere una asignación válida de espacio antes de su confirmación definitiva. | H04, H08, H11 | RF07, RF08, RF12 | MS01, MS02 |
| RN04 | El sistema debe contemplar mecanismos para identificar solicitudes potencialmente duplicadas. | H05 | RF01 | MS01 |
| RN05 | Los cambios de programación y las cancelaciones deben comunicarse a los participantes correspondientes. | H06, H09, H11 | RF03, RF08, RF14, RF15; RF12 cuando corresponda | MS01, MS04; MS02 si hay reserva |
| RN06 | Una sesión realizada debe conservar la información de asistencia e inasistencia conforme a las condiciones de participación vigentes. | H10, H11 | RF09, RF15 | MS01 |
| RN07 | El cierre debe permitir registrar los resultados y la información de seguimiento de la sesión. | H10, H11 | RF10, RF05 | MS01 |
| RN08 | Las solicitudes y sesiones deben poder consultarse de manera trazable por los usuarios autorizados. | H01, H02, H10, H11 | RF02, RF04, RF05, RF11 | MS01 |

Los identificadores RN01–RN08 son exclusivos de este análisis y no reemplazan la numeración oficial de requisitos del proyecto.

### Aspectos que requieren precisión funcional

- Definir qué combinación de datos y estados permite considerar dos solicitudes como duplicadas y si corresponde advertir o impedir su registro. Esto es distinto de evitar duplicados técnicos por reintentos.
- Establecer las restricciones exactas de disponibilidad de docentes, estudiantes y espacios, así como el procedimiento de asignación y sus excepciones.
- Determinar cuáles campos de resultados, acuerdos, recomendaciones e inasistencias son obligatorios en el cierre.
- Verificar la información institucional disponible en el contrato del SGA simulado, especialmente los horarios y la ocupación de espacios físicos.

## 5. Trazabilidad de necesidades funcionales

| Necesidad expresada | Requisitos relacionados | Servicio principal |
|---|---|---|
| Solicitar refuerzos en línea y consultar su estado. | RF01, RF02 | MS01 — Refuerzos |
| Consultar sesiones y disponibilidad para programar. | RF04, RF07, RF08 | MS01 — Refuerzos |
| Gestionar la asignación de espacios. | RF12 | MS02 — Espacios |
| Gestionar cambios, cancelaciones y respuestas a reprogramaciones. | RF03, RF08, RF15 | MS01 — Refuerzos |
| Comunicar los cambios del refuerzo. | RF14 | MS04 — Notificaciones |
| Registrar asistencia, resultados e historial. | RF09, RF10, RF05 | MS01 — Refuerzos |
| Disponer de información académica de referencia. | Apoyo a RF01, RF07, RF08 y RF12 | MS05 — Integración académica |

La entrevista no cubre todos los requisitos del PFC. La gestión de identidad, las funciones administrativas, la seguridad y otros requisitos permanecen sustentados por la especificación del proyecto, independientemente de que no hayan sido abordados en estas preguntas.

## 6. Línea base del proceso actual

| Indicador | Valor declarado | Fuente |
|---|---|---|
| Tiempo habitual de gestión manual por solicitud | 20 a 30 minutos | P08 |
| Tiempo de gestión con reprogramación o coordinación compleja | 45 minutos o más | P08 |

Estos valores constituyen una referencia inicial declarada por el docente. No se obtuvieron mediante cronometraje, no representan una media institucional y no permiten afirmar una reducción de tiempo lograda por el SGRA.

Se propone utilizar el tiempo de gestión de una solicitud como indicador de eficiencia del proceso de negocio. Para una evaluación posterior, conviene comparar casos equivalentes, delimitar el inicio y el fin de cada actividad y distinguir el esfuerzo activo de coordinación del tiempo transcurrido hasta la confirmación. Se deben registrar varias observaciones por escenario y especificar las condiciones de medición.

Este indicador es diferente del tiempo de respuesta técnico establecido en RNF01. La entrevista aporta una línea base sobre el proceso manual, pero no determina por sí sola nuevos umbrales de rendimiento del sistema.

## 7. Impacto arquitectónico

Los hallazgos se contrastan con los cinco microservicios seleccionados para E2.

| Microservicio | Relación con los resultados | Implicación arquitectónica |
|---|---|---|
| MS01 — Refuerzos | Directa: solicitudes, horarios, cambios, asistencia, resultados e historial. | Mantener la propiedad del ciclo de vida del refuerzo y sus reglas de consistencia. |
| MS02 — Espacios | Directa: dificultades de disponibilidad y coordinación de aulas. | Mantener la responsabilidad sobre reservas y asignaciones; evitar conflictos de ocupación en el ámbito del SGRA. |
| MS03 — Identidad y acceso | Indirecta: necesidad de identificar al estudiante y a los actores. | Mantener la gestión de cuentas, roles y permisos conforme a los requisitos del PFC. |
| MS04 — Notificaciones | Directa: comunicación de confirmaciones, cambios y cancelaciones. | Mantener el procesamiento recuperable de avisos sin revertir operaciones válidas ante fallos de correo. |
| MS05 — Integración académica | Indirecta: necesidad de información académica y disponibilidad. | Mantener el acceso a datos institucionales mediante el contrato con el SGA simulado, sin asumir su propiedad. |

La necesidad de gestionar refuerzos, espacios y comunicaciones se encuentra respaldada por las respuestas. La separación en cinco servicios, Database per Service y la existencia de un adaptador de integración son decisiones arquitectónicas del equipo, no elecciones efectuadas por el participante.

Los resultados no evidencian por sí mismos la necesidad de modificar los límites de los microservicios definidos en #101 ni la propiedad de datos establecida en #103. Sí aportan evidencia para revisar las validaciones de programación, la detección de duplicidades y el registro de resultados.

## 8. Relación con las actividades de arquitectura

| Issue | Aporte del levantamiento |
|---|---|
| [#101](https://github.com/Yukisan-uwo/PFC-SGRA/issues/101) — Descomposición | Contrasta las capacidades funcionales de refuerzos, espacios y notificaciones. |
| [#103](https://github.com/Yukisan-uwo/PFC-SGRA/issues/103) — Propiedad de datos | Refuerza la necesidad de mantener registros trazables y coordinar las asignaciones con las sesiones. |
| [#51](https://github.com/Yukisan-uwo/PFC-SGRA/issues/51) — Comunicación | Aporta contexto para distinguir las validaciones inmediatas de la comunicación diferida de cambios. |
| [#52](https://github.com/Yukisan-uwo/PFC-SGRA/issues/52) — Comunicación asíncrona | Sustenta la importancia de recuperar avisos y gestionar los cambios de programación. |
| [#102](https://github.com/Yukisan-uwo/PFC-SGRA/issues/102) — Diagramas C4 | Aporta contexto funcional para representar componentes e interacciones sin cambiar necesariamente la descomposición. |
| [#71](https://github.com/Yukisan-uwo/PFC-SGRA/issues/71) — CAP/PACELC | Aporta contexto para analizar la consistencia de reservas y horarios y el tratamiento de fallos. |

No se desprende de la entrevista una exigencia de utilizar REST, RMI, gRPC, RabbitMQ, Kafka o relojes lógicos. La selección de estos mecanismos debe justificarse a partir de las necesidades de comunicación, consistencia, rendimiento y complejidad del proyecto.

## 9. Conclusiones y seguimiento

La entrevista permitió identificar problemas de coordinación manual, cruces de horario, disponibilidad de espacios, duplicidad de solicitudes y dificultades en las reprogramaciones. También permitió reconocer la importancia del registro de asistencia, resultados y comunicación oportuna de cambios.

La estimación del tiempo de gestión manual aporta una referencia cuantitativa inicial para evaluar posteriormente la eficiencia del SGRA, con las limitaciones propias de una entrevista individual.

El análisis es compatible con la arquitectura de cinco microservicios y proporciona información adicional para las siguientes decisiones arquitectónicas. Los detalles funcionales que requieren precisión deberán compartirse con los integrantes responsables del refinamiento de requisitos. La comunicación al equipo, su registro en la bitácora y la comprobación del respaldo exigido por el issue #95 deben realizarse antes de declarar su cierre oficial.

## 10. Referencias internas

- [Guía de entrevista](guia-entrevista.md).
- [Registro de entrevista ENT-E2-D01](entrevista-docente-01.md).
- [Requisitos funcionales del SGRA](https://github.com/Yukisan-uwo/PFC-SGRA/blob/main/docs/secciones/06-requisitos.tex).
- [Documento de arquitectura del SGRA](https://github.com/Yukisan-uwo/PFC-SGRA/blob/main/docs/secciones/08-arquitectura.tex).
