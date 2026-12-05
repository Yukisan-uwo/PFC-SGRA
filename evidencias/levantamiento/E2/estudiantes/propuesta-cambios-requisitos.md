# Propuesta de actualización de requisitos funcionales
## Levantamiento estudiantil — E2

- **Proyecto:** Sistema de Gestión de Refuerzo Académico (SGRA).
- **Actividad de origen:** L01.1 — Issue #38.
- **Actividad destinataria:** L01.3 — Issue #96.
- **Responsable del levantamiento:** Belinda Toaquiza.
- **Responsable de validación:** Mario Zambrano.
- **Fecha:** 3 de diciembre de 2026.
- **Estado:** Revisada y acordada por el equipo.
- **Fecha de revisión:** 4 de diciembre de 2026.
- **Participantes:** 14.

## 1. Propósito

Presentar las necesidades funcionales identificadas mediante
el levantamiento estudiantil de E2 y establecer propuestas
de actualización del catálogo de requisitos de E1.

Las propuestas deberán contrastarse con los resultados
del levantamiento docente, las restricciones institucionales
y el alcance acordado para el SGRA.

Este documento no sustituye la validación y formalización
de requisitos correspondiente a L01.3.

## 2. Requisitos cuya conservación se propone

| RF | Funcionalidad | Evidencia | Propuesta |
| --- | --- | --- | --- |
| RF01 | Solicitud de refuerzos individuales y grupales. | P7: 35,7 % prefiere refuerzos grupales, 14,3 % individuales y 28,6 % depende del tema. | Mantener ambos tipos de atención. |
| RF02 | Consulta del estado de las solicitudes. | P4 y P5: diversidad de canales y barreras de comunicación. Respaldo indirecto. | Mantener el seguimiento centralizado. |
| RF05 | Historial y consulta de recursos académicos. | P13: 64,3 % desea consultar materiales del docente. | Mantener el historial como medio de acceso a los recursos. |
| RF07 | Programación presencial y virtual. | P9: 50 % manifiesta preferencias dependientes del tema y disponibilidad. | Mantener ambas modalidades. |
| RF10 | Registro de resultados y publicación de recursos. | P13: 64,3 % desea consultar materiales de apoyo. | Mantener la publicación de recursos académicos. |

## 3. Propuestas de modificación y ampliación

### PC-01. Preferencia de modalidad desde la solicitud

- **Requisitos afectados:** RF01 y RF07.
- **Hallazgo relacionado:** HE-03.
- **Fuente:** P9.

**Situación actual:**

El estudiante registra una solicitud indicando su
disponibilidad. La modalidad se establece posteriormente
por el docente durante la programación.

**Propuesta:**

Permitir que el estudiante indique su modalidad preferida
al registrar la solicitud:

- Presencial.
- Virtual.
- Sin preferencia.

La modalidad definitiva continuará siendo determinada
durante el proceso de programación.

**Aspectos por validar:**

- Si la preferencia debe ser obligatoria u opcional.
- Cómo comunicar al estudiante una modalidad diferente
  de la solicitada.


### PC-02. Consulta y selección de franjas horarias disponibles

- **Requisitos afectados:** RF01, RF07 y RF15.
- **Requisitos relacionados:** RF08, RF12 y RF14.
- **Hallazgo relacionado:** HE-05.
- **Fuente:** P10.
- **Respaldo:**
  - Elegir entre varias opciones propuestas por el docente:
    6 participantes (42,9 %).
  - Consultar los horarios disponibles del docente y
    seleccionar una franja: 1 participante (7,1 %).

**Situación actual:**

El estudiante registra una solicitud indicando su
disponibilidad y el docente establece directamente
la fecha y franja horaria al aceptar la solicitud.

No se contempla expresamente la consulta de franjas
disponibles antes de registrar una solicitud ni la
configuración de horarios específicos de atención
por parte del docente.

**Propuesta:**

Aprovechar la integración prevista con el Sistema de
Gestión Académica (SGA) para obtener los horarios
académicos de estudiantes y docentes.

A partir de esta información, el SGRA podrá identificar
franjas potencialmente disponibles, considerando también
los refuerzos previamente programados.

El docente podrá configurar, filtrar o restringir las
franjas que desea habilitar para la atención de refuerzos
académicos, sin necesidad de registrar nuevamente todos
sus horarios.

El estudiante podrá consultar las franjas habilitadas
y seleccionar aquella que resulte compatible con su
disponibilidad al registrar una solicitud de refuerzo.

Asimismo, se podrá evaluar la posibilidad de que el
docente proponga horarios alternativos cuando la franja
seleccionada no resulte conveniente.

La selección realizada por el estudiante constituye
una propuesta de programación y no una confirmación
automática de la sesión.

**Aspectos por validar:**

- Disponibilidad y actualización de los datos de
  horarios proporcionados por el SGA.
- Configuración de franjas recurrentes de atención.
- Posibilidad de bloquear temporalmente determinadas
  franjas por parte del docente.
- Duración de las franjas habilitadas.
- Validación de conflictos con horarios académicos
  y refuerzos previamente programados.
- Consulta de disponibilidad conjunta en solicitudes
  grupales.
- Posibilidad de proponer horarios alternativos.
- Plazos de respuesta y confirmación.
- Validación de disponibilidad al confirmar la sesión.
- Coordinación con la reserva de espacios físicos
  cuando la modalidad sea presencial.
- Comportamiento ante cambios en los horarios
  académicos proporcionados por el SGA.

**Consideraciones:**

Una franja libre en el horario académico no implica
necesariamente disponibilidad para atender refuerzos.

El SGRA deberá diferenciar las franjas potencialmente
libres de aquellas habilitadas por el docente.

El estudiante únicamente consultará las franjas
pertinentes para solicitar atención, sin necesidad
de acceder a información privada del docente ni
de otros estudiantes.

La información académica continuará siendo
responsabilidad del SGA, mientras que la configuración
de disponibilidad para refuerzos será administrada
por el SGRA.

Esta propuesta combina las preferencias identificadas
en la encuesta con las posibilidades de integración
académica previstas en el proyecto. Su aprobación
dependerá de la validación docente y de la factibilidad
de acceso a los datos del SGA.


### PC-03. Anticipación de la programación

- **Requisitos afectados:** RF07, RF08 y RF14.
- **Hallazgo relacionado:** HE-04.
- **Fuente:** P8.
- **Respaldo:** 7 de 14 participantes (50 %) prefieren
  conocer el horario con al menos 24 horas de anticipación.

**Situación actual:**

No se establece una anticipación mínima o recomendada
para confirmar o modificar la programación.

**Propuesta:**

Considerar una anticipación recomendada de 24 horas
para comunicar la programación definitiva.

Evaluar excepciones cuando exista disponibilidad y
acuerdo entre los participantes.

**Aspectos por validar:**

- Si debe establecerse como recomendación o restricción.
- Si corresponde aplicarla también a las reprogramaciones.
- Si el periodo debe ser configurable.

La encuesta no proporciona evidencia suficiente para
establecer las 24 horas como una restricción obligatoria.

### PC-04. Retiro individual de una sesión confirmada

- **Requisitos afectados:** RF03, RF09, RF14 y RF15.
- **Hallazgo relacionado:** HE-06.
- **Fuente:** P11.
- **Respaldo:** 8 de 14 participantes (57,1 %).

**Situación actual:**

RF03 permite cancelar solicitudes propias pendientes.
RF15 permite rechazar un horario reprogramado.

No se contempla el retiro individual de una sesión
confirmada que conserva su programación original.

**Propuesta:**

Permitir que un estudiante vinculado a una sesión
confirmada retire su participación sin cancelar
automáticamente la sesión de los demás estudiantes.

**Aspectos por validar:**

- Estados en los que se permitirá retirar la participación.
- Plazo límite para realizar el retiro.
- Diferenciación entre retiro y ausencia.
- Notificación al docente.
- Comportamiento cuando no quedan participantes.
- Tratamiento de la reserva del espacio.
- Posibilidad de reincorporación.

El retiro individual deberá distinguirse de la
cancelación de la solicitud completa.

### PC-05. Solicitud de reprogramación por el estudiante

- **Requisitos afectados:** RF08, RF14 y RF15.
- **Hallazgo relacionado:** HE-07.
- **Fuente:** P11.
- **Respaldo:**
  - Solicitar reprogramación: 5 participantes (35,7 %).
  - Proponer horarios alternativos: 4 participantes (28,6 %).

**Situación actual:**

La reprogramación se inicia mediante una decisión
del docente. El estudiante únicamente puede responder
al nuevo horario establecido.

**Propuesta:**

Permitir que el estudiante solicite una reprogramación
y, opcionalmente, indique horarios alternativos.

El docente conservará la responsabilidad de evaluar
la solicitud y confirmar cualquier modificación.

**Aspectos por validar:**

- Si se registrará un motivo obligatorio u opcional.
- Si la solicitud de cambio tendrá un estado independiente.
- Cómo responderá el docente.
- Cómo se gestionarán las solicitudes grupales.
- Qué sucede si la solicitud de cambio es rechazada.

La solicitud de reprogramación no deberá modificar
por sí sola el horario vigente.

### PC-06. Incorporación a refuerzos grupales existentes

- **Requisitos afectados:** RF01, RF04 y RF14.
- **Hallazgo relacionado:** HE-08.
- **Fuente:** P12.
- **Respaldo:** 7 de 14 participantes (50 %).

**Situación actual:**

El estudiante que registra una solicitud grupal
selecciona inicialmente a los demás participantes.

No existe un mecanismo explícito para consultar
sesiones grupales disponibles y solicitar la incorporación.

**Propuesta:**

Permitir que los estudiantes consulten refuerzos
grupales habilitados para recibir nuevos participantes
y soliciten su incorporación.

**Aspectos por validar:**

- Qué sesiones podrán mostrarse como disponibles.
- Pertenencia a la asignatura, curso y paralelo.
- Autorización del docente.
- Capacidad máxima de participantes.
- Fecha límite de incorporación.
- Privacidad de los datos de otros estudiantes.
- Actualización de la capacidad del espacio reservado.

No deberán exponerse motivos individuales, documentos
privados ni información académica de otros estudiantes.

### PC-07. Confirmación de participación grupal

- **Requisitos afectados:** RF01, RF14 y RF15.
- **Hallazgo relacionado:** HE-09.
- **Fuente:** P12.
- **Respaldo:** 4 de 14 participantes (28,6 %).

**Situación actual:**

El estudiante solicitante agrega compañeros a una
solicitud grupal. No se exige expresamente una
confirmación inicial individual.

**Propuesta:**

Evaluar un mecanismo de invitación que permita a
cada estudiante confirmar o rechazar su participación
en una solicitud grupal.

**Aspectos por validar:**

- Si la confirmación debe realizarse antes o después
  de la programación.
- Cómo se tratarán las invitaciones pendientes.
- Si una solicitud grupal puede continuar cuando
  solamente queda un participante.
- Cómo se coordinará con PC-02 y PC-04.

### PC-08. Organización de refuerzos grupales por el docente

- **Requisitos afectados:** RF01, RF06 y RF07.
- **Fuente:** P12.
- **Respaldo:** 6 de 14 participantes (42,9 %).

**Situación actual:**

El proceso comienza mediante una solicitud de
refuerzo registrada por un estudiante.

**Propuesta:**

Evaluar si el docente debería poder organizar sesiones
grupales por iniciativa propia, habilitando posteriormente
la participación de estudiantes de la asignatura.

**Aspectos por validar:**

- Si institucionalmente se permite iniciar refuerzos
  sin una solicitud estudiantil previa.
- Si esta funcionalidad pertenece al alcance del SGRA.
- Cómo se registrarán los participantes.
- Cómo se distinguirán las sesiones voluntarias de
  aquellas que puedan responder a disposiciones académicas.

Esta propuesta requiere especialmente el contraste
con el levantamiento docente.

### PC-09. Ampliación de la información posterior al refuerzo

- **Requisitos afectados:** RF05 y RF10.
- **Hallazgo relacionado:** HE-11.
- **Fuente:** P13.
- **Respaldo:**
  - Actividades sugeridas: 7 participantes (50 %).
  - Temas tratados: 6 participantes (42,9 %).
  - Observaciones y recomendaciones: 6 participantes (42,9 %).

**Situación actual:**

El docente registra observaciones, resultados y
materiales de apoyo. El estudiante puede consultar
el historial y descargar los recursos publicados.

No se define expresamente qué observaciones o
resultados pueden ser consultados por el estudiante.

**Propuesta:**

Ampliar la información académica disponible después
de una sesión realizada, considerando:

- Temas tratados.
- Recomendaciones dirigidas al estudiante.
- Actividades sugeridas para reforzar el aprendizaje.
- Materiales y recursos de apoyo.

**Aspectos por validar:**

- Qué información será obligatoria u opcional.
- Diferenciación entre observaciones internas y
  recomendaciones visibles para el estudiante.
- Visibilidad de información individual en sesiones grupales.
- Si se requieren campos independientes o si basta
  con ampliar los contenidos existentes.

No se propone crear necesariamente un nuevo requisito
para cada tipo de información.

### PC-10. Consulta de asistencia propia

- **Requisitos afectados:** RF05 y RF09.
- **Fuente:** P13.
- **Respaldo:** 1 de 14 participantes (7,1 %).

**Situación actual:**

El docente registra la asistencia de los participantes,
pero no se define expresamente su consulta desde
el perfil del estudiante.

**Propuesta:**

Evaluar la conveniencia de mostrar al estudiante
su propio registro de asistencia.

**Observación:**

La alternativa obtuvo un respaldo reducido en la
encuesta. No se recomienda priorizarla únicamente
a partir de estos resultados.

Su incorporación dependerá de su utilidad para el
seguimiento académico y del criterio institucional.

## 4. Funcionalidad adicional pendiente de discusión

### PC-11. Retroalimentación sobre la utilidad del refuerzo

- **Tipo:** Posible nuevo requisito funcional.
- **Hallazgo relacionado:** HE-12.
- **Fuente:** P14.
- **Respaldo:**
  - Muy útil o sumamente útil: 9 participantes (64,3 %).
  - Al menos moderadamente útil: 12 participantes (85,7 %).

**Situación actual:**

El SGRA no contempla un mecanismo específico para
que el estudiante exprese si el refuerzo recibido
le permitió resolver sus dudas académicas.

**Alternativa identificada:**

Permitir que, después de una sesión realizada,
el estudiante proporcione retroalimentación voluntaria
sobre la utilidad del apoyo recibido.

**Aspectos pendientes de discusión:**

- Pertinencia dentro del alcance del proyecto.
- Finalidad académica de la información recopilada.
- Formato de la retroalimentación.
- Visibilidad y confidencialidad de las respuestas.
- Responsables autorizados para consultar los resultados.
- Diferenciación respecto de una evaluación docente.
- Complejidad de implementación.

**Estado de la propuesta:**

Pendiente de discusión.

Aunque existe interés estudiantil, no se propone
incorporar todavía un nuevo requisito funcional
ni asignarle un identificador RF definitivo.

La decisión deberá contrastarse con el levantamiento
docente y los acuerdos del equipo.

## 5. Priorización preliminar de revisión

La prioridad indicada corresponde al orden sugerido
de revisión de las propuestas, no a una decisión
definitiva de implementación.

| ID | Propuesta | Prioridad de revisión |
| --- | --- | --- |
| PC-01 | Preferencia de modalidad. | Media |
| PC-02 | Selección entre propuestas horarias. | Alta |
| PC-03 | Anticipación de la programación. | Media |
| PC-04 | Retiro individual de sesiones confirmadas. | Alta |
| PC-05 | Solicitud de reprogramación por el estudiante. | Alta |
| PC-06 | Incorporación a refuerzos grupales existentes. | Alta |
| PC-07 | Confirmación de participación grupal. | Media |
| PC-08 | Organización de grupos por el docente. | Media |
| PC-09 | Información posterior al refuerzo. | Alta |
| PC-10 | Consulta de asistencia propia. | Baja |
| PC-11 | Retroalimentación estudiantil. | Por determinar |

## 6. Aspectos transversales por revisar

Las propuestas relacionadas con programación,
cancelación y participación grupal pueden modificar
el ciclo de vida de las solicitudes y sesiones.

Durante la formalización se recomienda comprobar:

- Diferenciación entre estado de la solicitud,
  programación, reserva y participación individual.
- Transiciones permitidas para cada actor.
- Responsabilidades de estudiantes y docentes.
- Validación de disponibilidad y capacidad.
- Notificaciones generadas por cada cambio.
- Tratamiento de solicitudes o respuestas pendientes.
- Conservación del historial y registro de decisiones.
- Visibilidad de información personal y académica.

Se deberá comprobar la coherencia entre los
requisitos modificados y los procesos existentes,
evitando duplicar funcionalidades o generar reglas
contradictorias.

## 7. Matriz de revisión y formalización

Después de revisar las encuestas estudiantiles y las entrevistas docentes, el equipo acordó incorporar cinco propuestas con ajustes a los requisitos existentes.

Las demás propuestas quedan pendientes de información adicional o se difieren para futuras entregas.

| Propuesta | Decisión | RF relacionados | Justificación |
|---|---|---|---|
| PC-01 | Aceptada con ajustes | RF01, RF07 | La modalidad indicada por el estudiante es una preferencia. |
| PC-02 | Pendiente de información | RF01, RF07, RF15 | Se requiere comprobar los horarios disponibles en el SGA. |
| PC-03 | Aceptada con ajustes | RF07, RF08, RF14 | Se recomienda comunicar la programación con 24 horas de anticipación. |
| PC-04 | Aceptada con ajustes | RF03, RF09, RF14, RF15 | El retiro individual no cancela la participación de los demás. |
| PC-05 | Aceptada con ajustes | RF08, RF14, RF15 | El docente conserva la decisión sobre la reprogramación. |
| PC-06 | Diferida | RF01, RF04, RF12, RF14 | Requiere definir las condiciones de incorporación. |
| PC-07 | Pendiente de información | RF01, RF14, RF15 | Se deben precisar las reglas de confirmación grupal. |
| PC-08 | Se mantiene el alcance actual | RF01, RF06, RF07 | El estudiante inicia el proceso de refuerzo. |
| PC-09 | Aceptada con ajustes | RF05, RF10 | Se amplía la información académica disponible. |
| PC-10 | Diferida | RF05, RF09 | Presenta poco respaldo en la encuesta. |
| PC-11 | Diferida | Sin asignar | Requiere definir la finalidad y privacidad de la información. |


Las decisiones podrán clasificarse como:

- Aceptada.
- Aceptada con modificaciones.
- Rechazada.
- Diferida para una entrega posterior.
- Pendiente de información adicional.

## 8. Limitaciones

Las propuestas se fundamentan en una muestra
voluntaria no probabilística de 14 estudiantes,
principalmente de la carrera de Software.

Los porcentajes representan las preferencias de
los participantes y no pueden generalizarse a
toda la población estudiantil.

Las preguntas de selección múltiple permiten
escoger varias alternativas, por lo que los
porcentajes no constituyen una clasificación
formal de prioridades.

Este documento se limita a las necesidades
funcionales identificadas durante L01.1.

Los requisitos no funcionales deberán revisarse
en las actividades correspondientes y conforme
avance el desarrollo del SGRA.

## 9. Evidencias y referencias internas

- [Instrumento aplicado](instrumento-encuesta.pdf).
- [Respuestas anonimizadas](respuestas-anonimizadas.csv).
- [Resultados descriptivos](resultados-descriptivos.csv).
- [Gráficos](graficos/).
- [Evidencias de aplicación](capturas/).
- [Documentación del levantamiento](README.md).
- [Requisitos actuales del SGRA](../../../../docs/secciones/06-requisitos.tex).
- [Issue #38 — Levantamiento estudiantil](https://github.com/Yukisan-uwo/PFC-SGRA/issues/38).
- [Issue #96 — Validación de requisitos](https://github.com/Yukisan-uwo/PFC-SGRA/issues/96).
