# Guía de entrevistas a docentes — SGRA E2

## 1. Información general

| Campo | Descripción |
|---|---|
| Proyecto | Sistema de Gestión de Refuerzo Académico (SGRA) |
| Entrega | E2 — Diseño de arquitectura distribuida |
| Actividad | L01.2 — Levantamiento de información y restricciones del dominio |
| Fecha de aplicación | D01: 4 de diciembre de 2026; D02: 4 de diciembre de 2026 |
| Modalidad | D01: presencial; D02: por confirmar |
| Participantes | Dos docentes (D01 y D02) |
| Responsable | Arquitecto del equipo SGRA |
| Técnica | Entrevista semiestructurada |

## 2. Objetivo

Identificar el proceso actual de gestión de los refuerzos académicos desde la perspectiva docente, sus dificultades, las necesidades de información y las restricciones del dominio, con el propósito de contrastar los requisitos del SGRA y sustentar las decisiones arquitectónicas de E2.

## 3. Procedimiento

La entrevista se organiza en tres momentos: presentación del propósito académico y revisión del consentimiento informado; aplicación de preguntas abiertas sobre el proceso actual, sus dificultades y necesidades; y cierre con agradecimiento al participante. Las respuestas se registran respetando su sentido original y se analizan por separado de las propuestas técnicas del equipo.

## 4. Preguntas aplicadas a D01 — Proceso actual y necesidades funcionales

| ID | Pregunta | Información que se busca obtener |
|---|---|---|
| P01 | ¿Cómo gestiona actualmente las solicitudes de refuerzo académico? | Canales de recepción, medios de registro y proceso de coordinación. |
| P02 | ¿Qué dificultades encuentra al organizar los refuerzos? | Conflictos, duplicidades y problemas de coordinación. |
| P03 | ¿Qué información necesita antes de aceptar una solicitud? | Información mínima necesaria para evaluar una solicitud. |
| P04 | ¿Cómo coordina los horarios y espacios físicos? | Actores involucrados, disponibilidad y asignación de espacios. |
| P05 | ¿Qué sucede cuando necesita reprogramar o cancelar un refuerzo? | Manejo de cambios, excepciones y comunicación. |
| P06 | ¿Qué información considera necesaria para registrar una sesión realizada? | Asistencia, resultados y trazabilidad de la sesión. |
| P07 | ¿Qué funcionalidades considera indispensables en un sistema de refuerzos? | Necesidades funcionales prioritarias. |
| P08 | ¿Cuánto tiempo aproximadamente le toma gestionar actualmente un refuerzo? | Estimación inicial del esfuerzo de coordinación manual. |

## 5. Preguntas aplicadas a D02 — Requisitos no funcionales

Objetivo complementario: contrastar el proceso actual desde otra perspectiva docente y conocer las expectativas sobre rendimiento, disponibilidad, usabilidad y compatibilidad de acceso. Se aplicaron cinco preguntas principales, con aclaraciones durante la conversación.

| ID | Pregunta | Información que se busca obtener |
|---|---|---|
| P01 | ¿Cuántas solicitudes de refuerzo recibe aproximadamente por semana y cuánto tiempo le toma gestionar cada una? | Línea base y modalidad de gestión actual. |
| P02 | ¿Qué tan rápido debería responder el sistema al consultar o registrar una solicitud? | Expectativas de rendimiento (RNF01). |
| P03 | ¿En qué días y horarios considera indispensable que el sistema esté disponible? | Expectativas de disponibilidad (RNF02). |
| P04 | ¿Qué características facilitarían el uso del sistema a docentes y estudiantes? | Usabilidad (RNF03) y necesidades complementarias. |
| P05 | ¿Desde qué dispositivos utilizaría normalmente el sistema? | Compatibilidad y portabilidad (RNF04). |

No se aplicaron preguntas específicas sobre auditoría, integridad, permisos, funciones administrativas ni responsabilidades de gestión de espacios en D02.

## 6. Consideraciones éticas y tratamiento de evidencias

- Utilizar las respuestas con fines académicos y dentro del alcance del consentimiento informado.
- Identificar al participante mediante los códigos D01 y D02 en la documentación de análisis.
- Mantener protegidos los datos personales, firmas y fotografías; su publicación requiere la autorización correspondiente.
- Diferenciar las respuestas del participante de las interpretaciones, reglas propuestas y decisiones arquitectónicas del equipo.
- Considerar los tiempos declarados como estimaciones del participante, no como mediciones experimentales.
