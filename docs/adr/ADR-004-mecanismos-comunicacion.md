
# ADR-004 — Mecanismos de comunicación del SGRA

**Estado:** Aceptado por el equipo.
**Fecha de aceptación:** 5 de diciembre de 2026.
**Responsable:** Khriz Coronel.

## 1. Contexto

La descomposición del SGRA en cinco microservicios requiere establecer mecanismos de comunicación que permitan consultar información académica, coordinar reservas y gestionar notificaciones.

Durante E1 se implementó REST sobre HTTP con JSON para comprobar la comunicación entre dos servicios. En E2 se amplía esta estrategia considerando las operaciones síncronas y asíncronas del sistema.

## 2. Alternativas consideradas

Las alternativas fueron evaluadas mediante las matrices multicriterio del apartado de comunicación.

### Comunicación síncrona

| Alternativa | Valoración sobre 5 |
|---|---:|
| REST | 4,75 |
| Java RMI | 3,10 |
| gRPC | 4,00 |

### Comunicación asíncrona

| Alternativa | Valoración sobre 5 |
|---|---:|
| Outbox + HTTP | 4,05 |
| Outbox + RabbitMQ | 4,25 |
| Outbox + Kafka | 3,00 |

Las valoraciones consideran facilidad de implementación, adecuación al SGRA, recuperación ante fallos, mantenibilidad, rendimiento potencial y despliegue.

Estos resultados corresponden a una evaluación cualitativa y no a mediciones experimentales.

## 3. Decisión

El equipo acuerda adoptar una estrategia híbrida:

- REST sobre HTTP con JSON para operaciones que requieren respuesta inmediata.
- RabbitMQ mediante AMQP 0-9-1 para comandos y eventos que admiten procesamiento diferido.
- Transactional Outbox para conservar los cambios de negocio y los mensajes pendientes dentro de una misma transacción local.
- Consumidores idempotentes para evitar efectos duplicados durante la recuperación de mensajes.

REST conserva la compatibilidad con Spring Boot, OpenAPI y los servicios desarrollados durante E1.

RabbitMQ permite separar el procesamiento de reservas y notificaciones de las solicitudes inmediatas.

## 4. Distribución de responsabilidades

| Servicio | Comunicación |
|---|---|
| MS01 — Refuerzos | REST, productor y consumidor de mensajes |
| MS02 — Espacios | REST, productor y consumidor de mensajes |
| MS03 — Identidad | REST |
| MS04 — Notificaciones | REST y consumidor de eventos |
| MS05 — Integración Académica | REST |

Las operaciones síncronas utilizan contratos explícitos, autenticación, autorización y tiempos de espera limitados.

Las operaciones asíncronas contemplan colas durables, confirmaciones de publicación, reconocimiento de entregas, reintentos controlados y colas de mensajes fallidos.

## 5. Consistencia y recuperación

Cada microservicio conserva la propiedad de sus datos y utiliza transacciones locales.

Los mensajes incluyen identificadores únicos, identificadores de correlación y versiones de esquema.

Las versiones de programación permiten identificar resultados obsoletos y evitar que una respuesta anterior modifique el estado vigente de un refuerzo.

La comunicación se diseña para admitir entregas repetidas, sin garantizar procesamiento exactamente una vez.

## 6. Consecuencias

### Beneficios

- Separación de operaciones inmediatas y diferidas.
- Reutilización de los contratos REST existentes.
- Menor acoplamiento temporal entre productores y consumidores de eventos.
- Recuperación de publicaciones pendientes.
- Trazabilidad mediante identificadores de correlación.

### Limitaciones

- Mayor complejidad de configuración y monitoreo.
- Consistencia eventual en determinados procesos.
- Necesidad de controlar mensajes duplicados.
- Dependencia de la disponibilidad del broker.
- Una sola instancia de RabbitMQ no garantiza alta disponibilidad.

## 7. Alcance implementado en E2

La prueba de concepto implementa la comunicación REST entre Refuerzos e Integración Académica, utilizando persistencia independiente en PostgreSQL y autenticación mediante JWT.

El acceso externo se realiza mediante el API Gateway, mientras que las consultas internas del recorrido funcional utilizan un JWT independiente.

El registro de solicitudes incorpora la persistencia transaccional del evento SolicitudRegistrada en el Outbox.

El entorno Docker Compose integra cinco contenedores:

- API Gateway.
- Servicio de Refuerzos.
- Servicio de Integración Académica.
- PostgreSQL 17.
- RabbitMQ 4.4.1.

Se comprobó el funcionamiento del broker mediante sus verificaciones de salud y la conservación de su configuración persistente.

## 8. Verificación de la decisión

El recorrido funcional fue comprobado mediante las pruebas de desarrollo y la verificación independiente realizada por el responsable de calidad.

| Comprobación | Resultado |
|---|---|
| Despliegue mediante Docker Compose | Cinco contenedores saludables |
| Comunicación REST autenticada | HTTP 200 |
| Consulta sin autenticación | HTTP 401 |
| Registro de solicitud | HTTP 201 |
| Consulta individual y listado | HTTP 200 |
| Indisponibilidad del servicio académico | HTTP 503 |
| Recuperación de la comunicación | HTTP 200 |
| Persistencia del evento Outbox | Comprobada |
| Conservación de datos tras reinicio | Comprobada |
| Reproducción desde un clon limpio | Satisfactoria |

Estos resultados acreditan la integración del recorrido funcional definido para E2.

La publicación efectiva de eventos mediante RabbitMQ, los consumidores idempotentes y la recuperación distribuida de mensajes permanecen planificados para las siguientes etapas.

## 9. Artefactos relacionados

- [ADR-003](ADR-003-descomposicion-microservicios.md).
- [ADR-005](ADR-005-contenerizacion.md).
- [Mecanismos de comunicación](../secciones/09-comunicacion.tex).
- [Contrato OpenAPI](../../api/openapi.yaml).
- [Evidencias del recorrido MS01-MS05](../../evidencias/E2/recorrido-ms01-ms05/).
- [Evidencias del Gateway](../../evidencias/E2/gateway/).
- [Verificación independiente](../../evidencias/E2/ejecucion/).
- [Issue #109](https://github.com/Yukisan-uwo/PFC-SGRA/issues/109).
