
# ADR-005 — Estrategia de contenerización del SGRA

**Estado:** Aceptado por el equipo.

**Fecha inicial:** 4 de diciembre de 2026.

**Fecha de aceptación:** 5 de diciembre de 2026.

**Responsable:** Mario Zambrano.

**Issues:** #61, #62, #107, #108, #109 y #121.

## 1. Contexto

Durante E1, los servicios académico y de refuerzos se ejecutaban como procesos independientes en el equipo local.

Para E2 se requiere un entorno reproducible que permita construir los microservicios, gestionar sus dependencias, proteger su configuración y conservar los datos después de recrear los contenedores.

La estrategia considera la descomposición y propiedad de datos establecidas en ADR-003 y los mecanismos de comunicación seleccionados en ADR-004.

## 2. Alternativas consideradas

| Alternativa | Ventaja | Limitación |
|---|---|---|
| Ejecución local | Configuración inicial sencilla. | Dependencia del entorno de cada integrante. |
| Dockerfiles de una etapa | Menor complejidad de construcción. | Incluye herramientas de compilación innecesarias durante la ejecución. |
| Dockerfiles multi-stage y Docker Compose | Separación de construcción y ejecución, configuración reproducible y gestión de dependencias. | Requiere Docker y mantenimiento de las imágenes. |

Para la persistencia se analizaron las siguientes alternativas:

| Alternativa | Ventaja | Limitación |
|---|---|---|
| Base de datos compartida | Administración sencilla. | Acoplamiento entre dominios. |
| Bases privadas en una instancia PostgreSQL | Separación lógica y menor consumo de recursos. | Punto común de fallo. |
| Instancias independientes por servicio | Mayor aislamiento operativo. | Mayor consumo de recursos y complejidad administrativa. |

## 3. Decisión técnica

Utilizar Dockerfiles multi-stage y Docker Compose como estrategia de construcción y despliegue local del SGRA.

- Java JDK 21 y Maven Wrapper para la compilación.
- Java JRE 21 para la ejecución.
- Usuario sin privilegios de root en los contenedores Java.
- PostgreSQL 17 como motor de persistencia.
- Patrón Database per Service mediante cinco bases privadas.
- Credenciales independientes y permisos de conexión restringidos.
- RabbitMQ 4.4.1 como infraestructura de mensajería.
- Dos volúmenes nombrados para PostgreSQL y RabbitMQ.
- Tres redes bridge diferenciadas.
- Configuración externa mediante variables de entorno.
- Healthchecks mediante Spring Boot Actuator, pg_isready y rabbitmq-diagnostics.
- Dependencias de arranque mediante service_healthy.

La utilización de una instancia compartida de PostgreSQL reduce el consumo de recursos durante el desarrollo, conservando la propiedad lógica de los datos.

## 4. Alcance del despliegue

| Componente | Puerto interno | Estado en E2 |
|---|---:|---|
| API Gateway | 8080 | Funcional |
| MS01 — Refuerzos | 8081 | Funcional |
| MS05 — Integración Académica | 8082 | Funcional |
| PostgreSQL | 5432 | Operativo |
| RabbitMQ | 5672 | Operativo |

Únicamente el Gateway publica su puerto en la interfaz local del equipo anfitrión.

Los servicios MS02, MS03 y MS04 disponen de plantillas Dockerfile multi-stage, pero no forman parte del despliegue funcional porque todavía no cuentan con código ejecutable.

## 5. Distribución de datos

| Servicio | Base de datos | Usuario |
|---|---|---|
| Refuerzos | db_refuerzos | refuerzos_user |
| Espacios | db_espacios | espacios_user |
| Identidad | db_identidad | identidad_user |
| Notificaciones | db_notificaciones | notificaciones_user |
| Integración Académica | db_integracion | integracion_user |

Las cuentas de aplicación disponen de permisos de conexión restringidos a sus respectivas bases.

MS01 y MS05 utilizan persistencia JDBC y migraciones independientes mediante Flyway.

Las bases de los tres servicios restantes están preparadas para su implementación posterior.

## 6. Redes y volúmenes

| Red | Componentes | Interna |
|---|---|---|
| sgra-interna | Gateway, MS01 y MS05 | No |
| sgra-datos | PostgreSQL, MS01 y MS05 | Sí |
| sgra-mensajes | MS01 y RabbitMQ | Sí |

| Volumen | Finalidad |
|---|---|
| datos-postgres | Conservación de las bases privadas. |
| datos-rabbitmq | Conservación del estado persistente del broker. |

RabbitMQ inicia independientemente del recorrido REST porque la publicación de eventos todavía no está implementada.

## 7. Consecuencias

### Beneficios

- Construcción reproducible de las aplicaciones.
- Separación lógica de los datos.
- Conservación de información mediante volúmenes persistentes.
- Configuración externa y protección de credenciales.
- Reducción de la exposición directa de los servicios.
- Detección de problemas durante el arranque.

### Limitaciones

- PostgreSQL constituye un punto común de fallo.
- Las bases privadas comparten los recursos de una instancia.
- Un único broker y un único Gateway no garantizan alta disponibilidad.
- Los healthchecks no sustituyen las pruebas funcionales.
- No se han incorporado mecanismos de replicación ni failover.

## 8. Verificación realizada

### Comprobaciones iniciales

Durante el 3 y 4 de diciembre se comprobó:

- Construcción y ejecución de dos imágenes Java.
- Comunicación REST mediante Docker.
- Indisponibilidad y recuperación del servicio académico.
- Creación de cinco bases privadas.
- Matriz de 25 privilegios de conexión.
- Rechazo de conexiones no autorizadas.
- Conservación de registros después de recrear PostgreSQL.
- Arranque saludable de tres contenedores.

### Comprobaciones finales

El 5 de diciembre se verificaron los siguientes resultados:

| Comprobación | Resultado |
|---|---|
| Validación de Docker Compose | Código de salida 0 |
| Construcción de imágenes funcionales | Tres imágenes |
| Usuario sin privilegios de root | Comprobado |
| Contenedores saludables | 5 de 5 |
| Redes configuradas | 3 de 3 |
| Volúmenes persistentes | 2 de 2 |
| Bases privadas | 5 de 5 |
| Privilegios CONNECT | 25 comprobaciones |
| Conexión a una base ajena | Rechazada |
| Puerto AMQP | 5672 activo |
| Virtual host de RabbitMQ | sgra disponible |
| Persistencia de PostgreSQL | Comprobada |
| Persistencia de la configuración del broker | Comprobada |
| Operación autenticada mediante Gateway | HTTP 200 |
| Operación sin token | HTTP 401 |
| Indisponibilidad del servicio académico | HTTP 503 |
| Recuperación del servicio académico | HTTP 200 |
| Reproducción desde un clon limpio | Satisfactoria |

Las pruebas funcionales también confirmaron el registro y recuperación de solicitudes, la persistencia independiente y el registro transaccional de eventos mediante Outbox.

## 9. Alcance pendiente

La decisión de contenerización fue aceptada por el equipo el 5 de diciembre de 2026, después de revisar los resultados de integración y las comprobaciones del entorno.

Para las siguientes etapas quedan previstas las siguientes actividades:

- Implementación funcional de MS02, MS03 y MS04.
- Integración institucional con el SGA.
- Publicación y consumo de mensajes mediante RabbitMQ.
- Incorporación de mecanismos de replicación y recuperación.
- Pruebas de respaldo y restauración.

## 10. Artefactos relacionados

- [ADR-003](ADR-003-descomposicion-microservicios.md).
- [ADR-004](ADR-004-mecanismos-comunicacion.md).
- [Docker Compose](../../docker-compose.yml).
- [Inicialización de PostgreSQL](../../docker/postgres/01-init-databases.sql).
- [Variables de ejemplo](../../.env.example).
- [Evidencias iniciales](../../evidencias/E2/contenerizacion/).
- [Evidencias finales](../../evidencias/E2/ejecucion/).
- [Evidencias del Gateway](../../evidencias/E2/gateway/).
- [Verificación independiente — #109](https://github.com/Yukisan-uwo/PFC-SGRA/issues/109).
