# Análisis consolidado de resultados de entrevistas docentes — SGRA E2

## 1. Contexto y alcance

| Campo | Descripción |
|---|---|
| Proyecto | Sistema de Gestión de Refuerzo Académico (SGRA) |
| Actividad | L01.2 |
| Fuentes | [D01](entrevista-docente-01.md) y [D02](entrevista-docente-02.md) |
| Fecha | D01: 4 de diciembre de 2026; D02: 4 de diciembre de 2026 |
| Modalidad | D01: presencial; D02: por confirmar |
| Participantes | Dos docentes (D01 y D02) |
| Responsable del análisis | Arquitecto del equipo SGRA |

El análisis identifica necesidades y restricciones del dominio a partir de las ocho preguntas de D01 y las cinco preguntas principales de D02. Los resultados representan dos perspectivas individuales y no se generalizan al conjunto de docentes de la institución. D01 conserva el registro de respuestas facilitado; D02 se sintetiza a partir de una transcripción automática.

## 2. Proceso actual de gestión de refuerzos

De acuerdo con las respuestas D01-P01, D01-P04 y D01-P05, las solicitudes se reciben principalmente por WhatsApp o de forma verbal. El docente registra la información en un cuaderno o en Excel, revisa su disponibilidad y coordina con el estudiante. Para los espacios físicos, el estudiante consulta las aulas libres con coordinación o secretaría, y el docente confirma el lugar y la hora. Los cambios y cancelaciones se comunican por el mismo canal.

El proceso depende de actividades manuales y de la coordinación entre distintos actores. La dispersión de la información y las dificultades para comprobar horarios y espacios favorecen la aparición de conflictos y duplicidades.

D02 describe otra práctica: refuerza contenidos dentro de las horas de clase, debido a las dificultades de reunir a estudiantes fuera de ellas. Esta modalidad no sigue necesariamente el flujo de solicitud y coordinación externa descrito por D01. El SGRA debe distinguir la gestión de solicitudes formales de las actividades de refuerzo integradas en la clase.

## 3. Sistematización de hallazgos

| ID | Hallazgo | Fuente | Necesidad identificada |
|---|---|---|---|
| H01 | Las solicitudes se reciben por WhatsApp o verbalmente. | D01-P01 | Disponer de un canal digital para registrar y consultar solicitudes. |
| H02 | La información se registra en cuadernos o Excel. | D01-P01 | Conservar información accesible y trazable desde el SGRA. |
| H03 | Se presentan cruces de horarios. | D01-P02 | Consultar y validar la disponibilidad al programar sesiones. |
| H04 | En ocasiones no existen aulas disponibles. | D01-P02 | Comprobar la disponibilidad de espacios físicos. |
| H05 | Las solicitudes pueden duplicarse. | D01-P02 | Definir criterios de identificación y prevención de duplicidades. |
| H06 | Los cambios de última hora dificultan la coordinación. | D01-P02, D01-P05 | Gestionar reprogramaciones y cancelaciones y comunicar sus efectos. |
| H07 | El docente necesita identificar al estudiante, curso, tema y tipo de refuerzo. | D01-P03 | Disponer de información suficiente para evaluar la solicitud. |
| H08 | La búsqueda de aulas requiere coordinación con secretaría o coordinación académica. | D01-P04 | Formalizar la consulta y asignación de espacios. |
| H09 | Los cambios se comunican por el mismo canal de coordinación. | D01-P05 | Mantener informados a los participantes. |
| H10 | Se requiere registrar asistencia, inasistencia, tema, resultados, recomendaciones y observaciones. | D01-P06 | Conservar el historial y los resultados de las sesiones. |
| H11 | Se consideran indispensables las solicitudes en línea, disponibilidad, programación, espacios, avisos y registro de resultados. | D01-P07 | Integrar estas capacidades en el flujo de gestión. |
| H12 | Gestionar una solicitud normalmente requiere entre 20 y 30 minutos. | D01-P08 | Reducir el esfuerzo de coordinación manual. |
| H13 | La gestión con reprogramaciones o varios participantes puede requerir 45 minutos o más. | D01-P08 | Facilitar el tratamiento de cambios y casos complejos. |
| H14 | D02 realiza refuerzos dentro de sus jornadas académicas y no cuantifica solicitudes externas ni su tiempo de gestión. | D02-P01 | Distinguir las modalidades de atención y no confundir duración de refuerzo con coordinación. |
| H15 | D02 espera una gestión rápida y atención oportuna antes de evaluaciones. | D02-P02 | Respuestas ágiles y seguimiento sin confundir demora técnica con aprobación humana. |
| H16 | D02 considera útil un acceso amplio, incluidos fines de semana, sujeto a la disponibilidad de los participantes. | D02-P03 y cierre | Separar disponibilidad técnica del horario de atención. |
| H17 | D02 valora la comunicación de sesiones y recordatorios anticipados, con un calendario como referencia. | D02-P04 | Facilitar consulta de agenda y evaluar preferencias de aviso. |
| H18 | D02 considera conveniente el acceso desde móvil, computador y tablet. | D02-P05 | Diseñar una interfaz web adaptable. |
| H19 | D02 diferencia el refuerzo por dificultades de comprensión de la recuperación de clases por ausencia docente. | D02, conversación final | Precisar el alcance del dominio. |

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
| RN09 | Diferenciar los refuerzos solicitados por dificultades de comprensión de la recuperación de clases por ausencia docente. No incorporar automáticamente las actividades realizadas dentro de clase como solicitudes formales. | H14, H19 | Alcance del dominio; RF01 | MS01 |
| RN10 | La programación depende de la disponibilidad de los participantes, independientemente de que el sistema esté accesible fuera del horario laboral. | H16 | RF07, RF08, RF15 | MS01; MS05 como apoyo |

Los identificadores RN01–RN10 son exclusivos de este análisis y no reemplazan la numeración oficial de requisitos del proyecto.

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
| Tiempo habitual de gestión manual por solicitud | 20 a 30 minutos | D01-P08 |
| Tiempo de gestión con reprogramación o coordinación compleja | 45 minutos o más | D01-P08 |
| Frecuencia semanal de solicitudes (D02) | No cuantificada | D02-P01 |
| Tiempo de gestión manual por solicitud (D02) | No cuantificado | D02-P01 |
| Duración de actividades de refuerzo dentro de clase (D02) | Una hora de refuerzo y aproximadamente 20 minutos al inicio de clase, según su relato | D02-P01 |

Los tiempos de gestión de D01 constituyen una referencia inicial declarada por ese participante. Los tiempos de D02 corresponden a actividades pedagógicas y no son comparables con el indicador de coordinación. No se calcula un promedio de ambos. No se obtuvieron mediante cronometraje, no representan una media institucional y no permiten afirmar una reducción de tiempo lograda por el SGRA.

Se propone utilizar el tiempo de gestión de una solicitud como indicador de eficiencia del proceso de negocio. Para una evaluación posterior, conviene comparar casos equivalentes, delimitar el inicio y el fin de cada actividad y distinguir el esfuerzo activo de coordinación del tiempo transcurrido hasta la confirmación. Se deben registrar varias observaciones por escenario y especificar las condiciones de medición.

Este indicador es diferente del tiempo de respuesta técnico establecido en RNF01. La entrevista aporta una línea base sobre el proceso manual, pero no determina por sí sola nuevos umbrales de rendimiento del sistema.

## 7. Contraste de requisitos no funcionales y aspectos no cubiertos

| Requisito | Evidencia de D02 | Decisión o alcance del contraste |
|---|---|---|
| RNF01 — Rendimiento | Gestión rápida y atención oportuna; sin umbral técnico declarado (P02). | Conservar el umbral de E1 de 5 segundos y las condiciones de carga establecidas. Validarlo mediante pruebas; no atribuir a D02 los 4 ms del entrevistador. |
| RNF02 — Disponibilidad | Acceso amplio, incluso fines de semana según necesidades y disponibilidad de las partes (P03 y cierre). | Conservar la meta de 99,5 % mensual. Disponibilidad técnica no equivale a atención humana permanente; verificar con monitoreo y pruebas. |
| RNF03 — Usabilidad | Agenda y recordatorios anticipados (P04). | Considerar estas expectativas al diseñar y evaluar la interfaz. No demuestra cumplimiento de criterios de usabilidad. |
| RNF04 — Portabilidad/compatibilidad | Acceso desde móvil, computador y tablet (P05). | Considerar diseño web adaptable y verificar los dispositivos y navegadores previstos por el requisito. No exige aplicaciones nativas. |
| RNF05 — Auditoría | Sin pregunta específica. | Conservar criterios de E1; requiere verificación técnica. |
| RNF06 — Integridad | Sin pregunta específica. | Conservar criterios de E1; requiere verificación técnica. |
| Seguridad y RF13 — Administración | Sin evidencia directa suficiente. | No modificar funciones administrativas ni controles de seguridad por esta entrevista. |
| RF11 y RF12 — Coordinación y espacios | D02 no profundizó en responsabilidades institucionales. D01 aporta contexto de búsqueda de aulas. | No atribuir competencias administrativas o institucionales nuevas a partir de las entrevistas. |

### Oportunidades funcionales para comunicar al equipo

- Evaluar una vista de agenda de sesiones (RF04) y recordatorios anticipados o configurables (RF14), verificando su alcance actual.
- Google Calendar es una referencia de experiencia de uso, no una integración externa aprobada. Los ejemplos de Gmail y avisos múltiples se discutieron durante la entrevista; no obligan a incorporar nuevas dependencias.
- Precisar el límite entre refuerzo y recuperación de clases y los criterios para solicitudes duplicadas. La definición final corresponde a los responsables de requisitos.

## 8. Impacto arquitectónico

Los hallazgos se contrastan con los cinco microservicios seleccionados para E2.

| Microservicio | Relación con los resultados | Implicación arquitectónica |
|---|---|---|
| MS01 — Refuerzos | Directa: solicitudes, horarios, cambios, asistencia, resultados e historial. | Mantener la propiedad del ciclo de vida del refuerzo y sus reglas de consistencia. |
| MS02 — Espacios | Directa: dificultades de disponibilidad y coordinación de aulas. | Mantener la responsabilidad sobre reservas y asignaciones; evitar conflictos de ocupación en el ámbito del SGRA. |
| MS03 — Identidad y acceso | Indirecta: necesidad de identificar al estudiante y a los actores. | Mantener la gestión de cuentas, roles y permisos conforme a los requisitos del PFC. |
| MS04 — Notificaciones | Directa: comunicación de confirmaciones, cambios y cancelaciones. | Mantener el procesamiento recuperable de avisos sin revertir operaciones válidas ante fallos de correo. |
| MS05 — Integración académica | Indirecta: necesidad de información académica y disponibilidad. | Mantener el acceso a datos institucionales mediante el contrato con el SGA simulado, sin asumir su propiedad. |

D02 refuerza la necesidad de programaciones flexibles en MS01 y de avisos oportunos en MS04. El acceso desde varios dispositivos afecta principalmente al frontend; la disponibilidad y rendimiento son transversales. Las consultas de contexto académico son compatibles con MS05. No se deduce una nueva responsabilidad para MS02 o MS03 ni se requiere una integración con Google Calendar.

La necesidad de gestionar refuerzos, espacios y comunicaciones se encuentra respaldada por las respuestas. La separación en cinco servicios, Database per Service y la existencia de un adaptador de integración son decisiones arquitectónicas del equipo, no elecciones efectuadas por el participante.

Los resultados no evidencian por sí mismos la necesidad de modificar los límites de los microservicios definidos en #101 ni la propiedad de datos establecida en #103. Sí aportan evidencia para revisar las validaciones de programación, la detección de duplicidades y el registro de resultados.

## 9. Conclusiones y seguimiento

D01 permitió identificar problemas de coordinación manual, cruces de horario, disponibilidad de espacios, duplicidad de solicitudes y dificultades en las reprogramaciones. También permitió reconocer la importancia del registro de asistencia, resultados y comunicación oportuna de cambios.

D02 complementa estos resultados con expectativas cualitativas de rendimiento, acceso amplio, agenda, recordatorios y compatibilidad. No establece umbrales técnicos ni cuantifica solicitudes semanales o tiempos de coordinación. Los requisitos RNF01–RNF04 se contrastan cualitativamente y RNF05–RNF06 y RF13 no se validan mediante esta segunda entrevista.

La estimación del tiempo de gestión manual aporta una referencia cuantitativa inicial para evaluar posteriormente la eficiencia del SGRA, con las limitaciones propias de una entrevista individual.

El análisis es compatible con la arquitectura de cinco microservicios y proporciona información adicional para las siguientes decisiones arquitectónicas. Los detalles funcionales que requieren precisión deberán compartirse con los integrantes responsables del refinamiento de requisitos. La comunicación al equipo, su registro en la bitácora y la comprobación del consentimiento y respaldo exigidos para cada entrevista por el issue #95 deben realizarse antes de declarar su cierre oficial.
