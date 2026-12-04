
# ADR-005 — Estrategia de contenerización del SGRA

**Estado:** Propuesto; configuración inicial implementada y verificada.
**Fecha:** 4 de diciembre de 2026.
**Responsable:** Mario Zambrano.
**Issues:** #61, #62, #107 y #108.

## Contexto

Durante E1, los servicios académico y de refuerzos se ejecutaban como procesos independientes en el equipo local.

Para E2 se requiere un entorno reproducible que permita construir los microservicios, gestionar sus dependencias y conservar los datos después de recrear los contenedores.

La estrategia considera la descomposición y propiedad de datos establecidas en el ADR-003.

## Alternativas consideradas

| Alternativa | Ventaja | Limitación |
| --- | --- | --- |
| Ejecución local | Configuración inicial sencilla. | Dependencia del entorno de cada integrante. |
| Dockerfiles de una etapa | Menor complejidad de construcción. | Incluye herramientas de compilación innecesarias durante la ejecución. |
| Dockerfiles multi-stage y Docker Compose | Separación de construcción y ejecución, configuración reproducible y gestión de dependencias. | Requiere Docker y mantenimiento de las imágenes. |

Para la persistencia se consideraron una base compartida, bases privadas en una instancia PostgreSQL e instancias independientes por servicio.

## Decisión

Utilizar Dockerfiles multi-stage y Docker Compose como estrategia de construcción y despliegue local del SGRA.

- Java JDK 21 y Maven Wrapper para la compilación.
- Java JRE 21 para la ejecución.
- Usuario sin privilegios de root en los contenedores Java.
- PostgreSQL 17 como motor de persistencia.
- Patrón Database per Service mediante cinco bases privadas en una instancia PostgreSQL.
- Credenciales independientes y permisos de conexión restringidos.
- Volumen nombrado para conservar los datos.
- Redes bridge diferenciadas para aplicación y persistencia.
- Configuración externa mediante variables de entorno.
- Spring Boot Actuator y pg_isready para las comprobaciones de salud.
- Dependencias de arranque mediante service_healthy.

La instancia compartida reduce el consumo de recursos y simplifica la administración del entorno de desarrollo.

## Distribución de datos

| Servicio | Base de datos | Usuario |
| --- | --- | --- |
| Refuerzos | db_refuerzos | refuerzos_user |
| Espacios | db_espacios | espacios_user |
| Identidad | db_identidad | identidad_user |
| Notificaciones | db_notificaciones | notificaciones_user |
| Integración académica | db_integracion | integracion_user |

Las cuentas de aplicación no disponen de privilegios administrativos ni permisos de conexión a las bases de otros servicios.

## Consecuencias

### Beneficios

- Construcción reproducible de los servicios.
- Separación lógica de los datos.
- Conservación de información mediante un volumen persistente.
- Configuración independiente del equipo anfitrión.
- Detección de problemas durante el arranque.

### Limitaciones

- PostgreSQL constituye un punto común de fallo.
- Las bases comparten los recursos de una instancia.
- Los healthchecks no garantizan alta disponibilidad.
- La configuración local no incorpora replicación ni failover.

## Verificación realizada

El 3 y 4 de diciembre se comprobó:

- Construcción y ejecución de las dos imágenes Java existentes.
- Comunicación REST mediante la red Docker.
- Indisponibilidad y recuperación del servicio académico.
- Creación de cinco bases privadas.
- Matriz de 25 privilegios de conexión.
- Rechazo de una conexión a una base ajena.
- Conservación de registros después de recrear PostgreSQL.
- Estado saludable de los tres contenedores existentes.

## Pendientes

Integrar la persistencia JDBC de los microservicios, el API Gateway y la autenticación del recorrido funcional de E2.

## Artefactos relacionados

- [ADR-003](ADR-003-descomposicion-microservicios.md).
- [Docker Compose](../../docker-compose.yml).
- [Inicialización de PostgreSQL](../../docker/postgres/01-init-databases.sql).
- [Variables de ejemplo](../../.env.example).
- [Evidencias](../../evidencias/E2/contenerizacion/).
