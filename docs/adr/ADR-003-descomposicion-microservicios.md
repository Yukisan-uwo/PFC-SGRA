# ADR-003 — Descomposición del SGRA en microservicios

**Estado:** Propuesto; pendiente de revisión del equipo.  
**Fecha de elaboración:** 3 de diciembre de 2026.  
**Responsable de la propuesta:** Bryan Lombeida.  
**Issues:** [#101 — Justificar la descomposición](https://github.com/Yukisan-uwo/PFC-SGRA/issues/101), [#103 — Definir la propiedad de datos](https://github.com/Yukisan-uwo/PFC-SGRA/issues/103) y [#74 — Registrar la descomposición](https://github.com/Yukisan-uwo/PFC-SGRA/issues/74).

## Contexto

El [ADR-000](ADR-000-alcance-reutilizacion-tecnologias.md) fija el alcance funcional y las tecnologías de referencia. El [ADR-001](ADR-001-estilo-arquitectura.md) documenta la propuesta de E1 de conservar un backend modular e integrarlo con un SGA simulado. El [ADR-002](ADR-002-mecanismo-comunicacion.md) registra la comunicación REST/HTTP con JSON de la demostración E1. Esa demostración no valida la arquitectura completa de E2.

RF06–RF10 y RF15 vinculan aceptación, programación, participación, asistencia y cierre. RF12 incorpora un ciclo de reservas con estados y reglas propios. RF14 exige conservar los avisos fallidos para reintento sin revertir los cambios de negocio. Varios servicios necesitan datos institucionales cuyo propietario sigue siendo el SGA.

## Alternativas consideradas

| Alternativa | Evaluación |
| --- | --- |
| Tres servicios: Refuerzos (incluye Espacios), Identidad y Notificaciones | Reduce despliegues, pero mezcla el ciclo del refuerzo con las reglas de reserva y jurisdicción. |
| Cuatro servicios: Refuerzos, Espacios, Identidad y Notificaciones | Separa reservas, pero deja la adaptación al SGA en cada consumidor o en una biblioteca compartida. |
| Cinco servicios: los cuatro anteriores más Integración Académica | Conserva el núcleo cohesionado y centraliza la adaptación del contrato del SGA; añade un salto de red y una dependencia operativa común. |
| Ocho servicios: Solicitudes, Programación, Ejecución, Seguimiento, Espacios, Identidad, Administración y Notificaciones | Permite más despliegues independientes, pero obliga a coordinar remotamente más transiciones del mismo refuerzo. |

## Decisión propuesta

Adoptar cinco servicios con propiedad exclusiva de sus datos: **Refuerzos** para el ciclo de vida del refuerzo, **Espacios** para las reservas, **Identidad** para cuentas y administración global, **Notificaciones** para los avisos y **Integración Académica** para el acceso al SGA. El Gateway y Angular quedan fuera del conteo de microservicios. Cada servicio tendrá una base privada y los demás operarán por contratos. El [catálogo y la matriz de propiedad](../secciones/08-arquitectura.tex) detallan los límites.

Refuerzos decide los cambios de estado del refuerzo; Espacios decide las asignaciones y liberaciones. El SGA mantiene la propiedad de los datos institucionales. Integración Académica adapta las consultas sin asumir validaciones de negocio. La entrega de avisos se coordinará con la decisión de comunicación de E2.

## Consecuencias y revisión pendiente

- La descomposición reduce la coordinación remota dentro del ciclo del refuerzo, pero requiere coordinar y recuperar fallos en operaciones entre Refuerzos, Espacios y Notificaciones.
- Se propone [Cache-Aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside) para consultas repetidas a catálogos que toleren desfase. Las acciones críticas requieren comprobar la vigencia en la fuente. El efecto sobre la latencia y la carga del SGA se evaluará bajo las condiciones de RNF01.
- Se debe confirmar si el contrato del SGA proporciona el catálogo y la ocupación institucional de espacios, y acordar cómo proceder cuando dicha información no pueda verificarse.
- La aceptación de la propuesta, sus modificaciones y su relación con el C4 de nivel 3 deberán documentarse después de la revisión de diseño del equipo.
