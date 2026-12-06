# ADR-003 — Descomposición del SGRA en microservicios

**Estado:** Aceptado por el equipo.

**Fecha de elaboración:** 3 de diciembre de 2026.

**Fecha de actualización:** 5 de diciembre de 2026.

**Fecha de aceptación:** 5 de diciembre de 2026.

**Responsable de la propuesta:** Bryan Lombeida.

## 1. Contexto

Durante E1 se consideró una arquitectura basada en un backend modular,
documentada en el ADR-001. El ADR-002 estableció REST sobre HTTP con
mensajes JSON para la demostración de comunicación entre servicios.

Para E2 se requiere evolucionar hacia una arquitectura de microservicios
que permita separar las responsabilidades del negocio, establecer la
propiedad independiente de los datos y definir mecanismos de comunicación
entre servicios.

La descomposición considera los requisitos RF01–RF15, los requisitos no
funcionales, la documentación del SGRA original y los resultados del
levantamiento actualizado.

Las operaciones de aceptación, programación, participación, asistencia
y cierre presentan una relación funcional estrecha. Las reservas físicas,
la identidad, las notificaciones y la integración institucional poseen
responsabilidades diferenciadas.

## 2. Criterios de decisión

- Cohesión de las responsabilidades del negocio.
- Bajo acoplamiento entre servicios.
- Independencia de los datos.
- Facilidad de implementación y mantenimiento.
- Complejidad de las comunicaciones distribuidas.
- Rendimiento y disponibilidad.
- Capacidad operativa del equipo.
- Trazabilidad con los requisitos funcionales y no funcionales.

## 3. Alternativas consideradas

| Alternativa | Ventajas | Limitaciones |
|---|---|---|
| Tres microservicios | Menor cantidad de despliegues y comunicaciones. | Refuerzos concentra las responsabilidades de reservas y sus reglas específicas. |
| Cuatro microservicios | Separa las reservas del ciclo de vida del refuerzo. | La adaptación al SGA debe distribuirse entre los consumidores o mantenerse mediante una biblioteca compartida. |
| Cinco microservicios | Conserva unido el dominio principal y centraliza la integración académica. | Introduce una dependencia común y un salto adicional de red. |
| Ocho microservicios | Mayor separación de capacidades y despliegues independientes. | Incrementa la coordinación distribuida entre operaciones estrechamente relacionadas. |

## 4. Decisión arquitectónica

Se propone la alternativa de cinco microservicios, organizada según
las responsabilidades del dominio y la propiedad de los datos.

### MS01 — Servicio de refuerzos académicos

Nombre técnico: `servicio-refuerzos`.

Responsable del ciclo de vida de las solicitudes y sesiones de refuerzo,
programación, participación, asistencia, resultados, recursos,
seguimiento e historial.

Requisitos: RF01–RF11, RF15 y los parámetros de refuerzo de RF13.2.

Base de datos: `db_refuerzos`.

### MS02 — Servicio de espacios físicos

Nombre técnico: `servicio-espacios`.

Responsable de las reservas, disponibilidad, asignaciones,
revalidaciones, liberaciones, tipos de espacios y jurisdicciones.

Requisitos: RF12 y los parámetros de espacios de RF13.2.

Base de datos: `db_espacios`.

### MS03 — Servicio de identidad y acceso

Nombre técnico: `servicio-identidad`.

Responsable de las cuentas, autenticación, roles, permisos,
identidad visual y coordinación de funciones administrativas.

Cada servicio conserva sus propios registros de auditoría.
MS03 consolida su consulta y coordina las operaciones autorizadas
de respaldo y restauración con la infraestructura.

Requisitos: RF13.1, RF13.3, RF13.4 y RF13.6.

Base de datos: `db_identidad`.

### MS04 — Servicio de notificaciones

Nombre técnico: `servicio-notificaciones`.

Responsable de procesar los acontecimientos que requieren avisos,
gestionar destinatarios, configurar el correo de salida y conservar
los estados e intentos de envío.

Requisitos: RF14 y RF13.5.

Base de datos: `db_notificaciones`.

### MS05 — Servicio de integración académica

Nombre técnico: `servicio-integracion-academica`.

Responsable de adaptar el contrato del SGA simulado y proporcionar
información académica a los servicios consumidores.

Apoya RF01, RF07, RF11, RF12 y RF13.1.

El SGA mantiene la autoridad sobre los datos institucionales.
MS05 no asume la propiedad de matrículas, asignaturas, docentes,
estudiantes ni horarios institucionales.

Base de datos: `db_integracion`, destinada a información técnica propia
de la integración. La caché conserva copias temporales y puede alojarse
fuera de PostgreSQL.

## 5. Propiedad de datos

Se propone el patrón Database per Service.

Cada microservicio dispone de una base de datos PostgreSQL
lógicamente privada, con credenciales técnicas independientes.

Para desarrollo y pruebas, las cinco bases pueden alojarse en una
misma instancia PostgreSQL, reduciendo el costo de infraestructura.

Los servicios no acceden directamente a las bases de otros dominios.
Las interacciones se realizan mediante contratos de comunicación.

La instancia compartida constituye un punto de fallo común.
Esta limitación deberá considerarse en el análisis de disponibilidad,
respaldo y recuperación.

## 6. Comunicación entre servicios

Se propone REST sobre HTTP con JSON para las operaciones síncronas
que requieren una respuesta antes de continuar, y RabbitMQ mediante
AMQP 0-9-1 para las interacciones asíncronas de reservas y notificaciones.

Se contempla Transactional Outbox, consumidores idempotentes,
reintentos controlados y compensaciones cuando corresponda.

La coherencia de las programaciones se controla mediante versiones
y revisiones de las entidades del dominio.

El diseño detallado se documenta en los issues
[#51](https://github.com/Yukisan-uwo/PFC-SGRA/issues/51) y
[#52](https://github.com/Yukisan-uwo/PFC-SGRA/issues/52) y deberá
mantenerse alineado con ADR-004.

Angular y el API Gateway son componentes de presentación y acceso;
no se contabilizan como microservicios del negocio.

## 7. Justificación

La alternativa de cinco servicios conserva unido el ciclo de vida
del refuerzo, evitando distribuir innecesariamente operaciones
que comparten reglas y estados.

La separación de Espacios permite mantener independientes las
restricciones de disponibilidad, capacidad y jurisdicción.

Notificaciones permite recuperar los envíos fallidos sin revertir
las operaciones del dominio que originaron los avisos.

Integración Académica encapsula las particularidades del SGA
mediante una capa anticorrupción, evitando duplicar su adaptación
en distintos servicios.

La separación de Identidad permite centralizar la administración
de cuentas sin trasladar a este servicio las reglas de autorización
específicas de cada dominio.

## 8. Consecuencias

### Positivas

- Mayor separación de responsabilidades.
- Propiedad de datos claramente delimitada.
- Evolución independiente de los servicios.
- Menor acoplamiento respecto al sistema académico externo.
- Recuperación diferenciada de reservas y notificaciones.
- Trazabilidad entre requisitos y componentes arquitectónicos.

### Negativas

- Mayor cantidad de componentes desplegables.
- Dependencia de comunicaciones de red.
- Necesidad de mecanismos de resiliencia e idempotencia.
- Consistencia eventual en determinados flujos distribuidos.
- Dependencia operativa común de PostgreSQL y del servicio
  de integración académica.
- Incorporación de RabbitMQ como infraestructura adicional si se ratifica su uso.

### Medidas de mitigación

- Aplicar tiempos de espera y reintentos controlados.
- Utilizar caché con vigencia limitada para consultas académicas
  que toleren desfase.
- Verificar información institucional vigente en operaciones críticas.
- Utilizar transacciones locales para preservar las reglas del dominio.
- Aplicar compensaciones y reconciliación ante fallos parciales.
- Definir mecanismos de respaldo, monitoreo y recuperación.

## 9. Relación con los requisitos no funcionales

- RNF01: evaluar rendimiento y latencia de las comunicaciones.
- RNF02: analizar disponibilidad y recuperación de dependencias.
- RNF03: mantener una experiencia de usuario unificada.
- RNF04: conservar el acceso web desde los entornos establecidos.
- RNF05: registrar acciones críticas en el servicio propietario.
- RNF06: proteger la integridad y autorización de las operaciones.

La selección arquitectónica no acredita por sí sola el cumplimiento
de los requisitos no funcionales. Estos deberán comprobarse
mediante las verificaciones correspondientes.

## 10. Numeración y trazabilidad

ADR-003 identifica la decisión de descomposición de E2.

Los registros ADR-000, ADR-001 y ADR-002 conservan su contenido
y trazabilidad histórica.

La propuesta de E2 evoluciona el estilo arquitectónico considerado
en ADR-001, sin eliminar su registro original.

Cualquier antecedente de E1 que haya utilizado el identificador
ADR-003 deberá conservarse con un identificador histórico único,
incluyendo su numeración original y la actualización de las
referencias afectadas.

ADR-004 corresponde a la comunicación entre servicios y
ADR-005 a la estrategia de contenerización.

## 11. Documentación relacionada

- [Arquitectura del SGRA](../secciones/08-arquitectura.tex).
- [Comunicación entre servicios](../secciones/09-comunicacion.tex).
- [Análisis CAP y PACELC](../secciones/10-cap-pacelc.tex).
- [Diagramas C4 editables](../diagramas/E2/).
- [ADR-001 — Estilo de arquitectura](ADR-001-estilo-arquitectura.md).
- [ADR-002 — Mecanismo de comunicación](ADR-002-mecanismo-comunicacion.md).
- Issues [#74](https://github.com/Yukisan-uwo/PFC-SGRA/issues/74), [#101](https://github.com/Yukisan-uwo/PFC-SGRA/issues/101) y [#103](https://github.com/Yukisan-uwo/PFC-SGRA/issues/103).

## 12. Verificación y alcance implementado

La propuesta se encuentra documentada mediante las vistas C4,
el catálogo de microservicios, la matriz de propiedad de datos
y las estrategias de comunicación de E2.

La prueba de concepto de E2 implementa MS01 y MS05 dentro de un
recorrido seleccionado. El API Gateway está integrado con las
operaciones de solicitudes; PostgreSQL contiene las cinco bases
configuradas y MS01 y MS05 persisten sus datos con JDBC y
migraciones Flyway. El recorrido usa JWT externo e interno y datos
académicos sintéticos, y MS01 registra el evento de solicitud en
un Transactional Outbox. RabbitMQ se encuentra operativo como
infraestructura.

Estos resultados no convierten la propuesta en una implementación
completa: MS02, MS03 y MS04 no tienen funcionalidad completa, y la
publicación y el consumo de mensajes mediante RabbitMQ, la ejecución
completa de idempotencia, reintentos y recuperación, las solicitudes
grupales, los adjuntos, la programación completa de sesiones y la
integración con una fuente académica institucional real permanecen
pendientes. Las mediciones de rendimiento y las comprobaciones de
disponibilidad corresponden a etapas posteriores.
