# Revisión final del recorrido MS01–MS05 (#77)

La prueba se ejecutó con Java 21, Spring Boot 4.0.10 y PostgreSQL 17.7, en procesos locales separados y con un clúster PostgreSQL de prueba. El Gateway emitió el JWT real de `estudiante.demo`; las solicitudes nuevas se probaron directamente contra MS01. Los valores de autenticación se generaron fuera del repositorio. La [salida de verificación](salida.txt) recoge resultados de la ejecución, sin contraseñas ni JWT.

## Compilación y contratos

Desde la raíz, con Java 21 en `JAVA_HOME`:

```bash
(cd src/servicio-refuerzos && sh mvnw -B -ntp clean package)
(cd src/servicio-academico && sh mvnw -B -ntp clean package)
(cd gateway && sh mvnw -B -ntp package)
npx --yes @redocly/cli@2.87.0 bundle api/openapi-root.yaml -o api/openapi.yaml
npx --yes @redocly/cli@2.87.0 bundle api/internal/openapi.yaml -o /tmp/opencode/sgra77/interno.yaml
npx --yes @redocly/cli@2.87.0 lint --extends spec \
  api/openapi-root.yaml api/internal/openapi.yaml api/openapi.yaml /tmp/opencode/sgra77/interno.yaml
git diff --check
```

La revisión también habilitó en Redocly las reglas `no-invalid-schema-examples`, `no-invalid-media-type-examples`, `operation-operationId-unique` y `path-parameters-defined`. El consolidado interno fue temporal. Los dos GET de solicitudes declaran `503` con `ServicioNoDisponible`; los estados de implementación siguen iguales. Durante la comprobación de respuestas reales se detectó que `ProblemDetail` omitía `type` con su valor por defecto. Los errores de dominio de ambos servicios ahora lo serializan explícitamente.

## Preparación y reproducción HTTP

Completar todos los nombres definidos en `.env.example`. Para un entorno de prueba nuevo puede generarse un archivo externo al repositorio como sigue. Para un entorno existente, conservar las contraseñas que utiliza su volumen y añadir solo las variables faltantes.

```bash
mkdir -p /tmp/opencode/sgra77
(umask 077
  while IFS='=' read -r nombre _; do
    case "$nombre" in
      SGRA_JWT_SECRET|SGRA_INTERNO_JWT_SECRET)
        printf '%s=%s\n' "$nombre" "$(openssl rand -base64 32)" ;;
      POSTGRES_ADMIN_PASSWORD|DB_*_PASSWORD|SGRA_DEMO_PASSWORD)
        printf '%s=%s\n' "$nombre" "$(openssl rand -hex 24)" ;;
    esac
  done < .env.example > /tmp/opencode/sgra77/repro.env
)
```

En la ejecución local se inicializó un PostgreSQL 17.7 aislado en `127.0.0.1:15477`, con `sgra_admin`, autenticación TCP SCRAM y acceso local de inicialización por socket. Tras cargar las variables del archivo generado, se aplicó la inicialización y se arrancaron los JAR en tres terminales:

```bash
set -a
source /tmp/opencode/sgra77/repro.env
set +a

# En un directorio de datos nuevo, con los binarios de PostgreSQL 17 en PATH.
initdb -D /tmp/opencode/sgra77/repro-data -U sgra_admin \
  --auth-host=scram-sha-256 --auth-local=trust --pwfile=<(printf '%s\n' "$POSTGRES_ADMIN_PASSWORD")
pg_ctl -D /tmp/opencode/sgra77/repro-data -l /tmp/opencode/sgra77/repro-pg.log \
  -o '-p 15477 -k /tmp/opencode/sgra77 -h 127.0.0.1' -w start
psql -h /tmp/opencode/sgra77 -p 15477 -U sgra_admin -d postgres \
  -f docker/postgres/01-init-databases.sql

# Terminal MS05 (cargar repro.env antes de ejecutar).
SPRING_PROFILES_ACTIVE=poc SERVER_PORT=15882 \
SGRA_INTEGRACION_JDBC_URL=jdbc:postgresql://127.0.0.1:15477/db_integracion \
java -jar src/servicio-academico/target/servicio-academico-0.0.1-SNAPSHOT.jar

# Terminal MS01 (cargar repro.env antes de ejecutar).
SPRING_PROFILES_ACTIVE=poc SERVER_PORT=15881 SGRA_ACADEMICO_URL=http://127.0.0.1:15882 \
SGRA_REFUERZOS_JDBC_URL=jdbc:postgresql://127.0.0.1:15477/db_refuerzos \
java -jar src/servicio-refuerzos/target/servicio-refuerzos-0.0.1-SNAPSHOT.jar

# Terminal Gateway (cargar repro.env antes de ejecutar).
SERVER_PORT=15880 SGRA_REFUERZOS_URL=http://127.0.0.1:15881 \
java -jar gateway/target/api-gateway-0.0.1-SNAPSHOT.jar
```

```bash
for puerto in 15880 15881 15882; do curl -fsS "http://127.0.0.1:$puerto/actuator/health"; done
token=$(jq -n --arg p "$SGRA_DEMO_PASSWORD" '{usuario:"estudiante.demo",contrasena:$p}' |
  curl -fsS -H 'Content-Type: application/json' --data-binary @- \
    http://127.0.0.1:15880/api/v1/sesiones | jq -er .accessToken)
base=http://127.0.0.1:15881/api/v1/solicitudes
fecha=$(date -d tomorrow +%F)
registrar() {
  datos=$(jq -nc --argjson asignatura "$1" --arg motivo "$2" --arg fecha "$fecha" \
    '{asignaturaId:$asignatura,motivo:$motivo,tipoSesion:"INDIVIDUAL",modalidadPreferida:"PRESENCIAL",
      horarioPreferencia:{fecha:$fecha,horaInicio:"14:00:00",horaFin:"15:00:00"}}')
  curl -sS -w '\nHTTP %{http_code}\n' -H "Authorization: Bearer $token" \
    -F "solicitud=$datos;type=application/json" "$base"
}
curl -sS -i -H "Authorization: Bearer $token" "$base/opciones-academicas"
alta=$(registrar 15 'Necesito repasar algoritmos con el docente.')
printf '%s\n' "$alta"
id=$(printf '%s\n' "$alta" | sed '/^HTTP /d' | jq -er .id)
curl -sS -i -H "Authorization: Bearer $token" "$base/$id"
curl -sS -i -H "Authorization: Bearer $token" "$base?page=0&size=20"
registrar 17 'Necesito repasar algoritmos con el docente.'
registrar 16 'Necesito repasar algoritmos con el docente.'
registrar 15 '  corto  '
curl -sS -i "$base"
```

Para comprobar indisponibilidad, detener solo el proceso MS05 de prueba, repetir el alta válida y comprobar `503` sin nuevas filas. Volver a iniciar MS05 y repetir la consulta de opciones. Reiniciar ambos servicios sin tocar PostgreSQL y consultar de nuevo el ID guardado. La comprobación de acceso ajeno utilizó un JWT de prueba firmado únicamente en el entorno aislado para `estudiante.aislamiento.demo`; esa cuenta no se agregó al login.

## Comprobación SQL y Outbox

```bash
ref_db() { PGPASSWORD="$DB_REFUERZOS_PASSWORD" psql -XAt -h 127.0.0.1 -p 15477 -U refuerzos_user "$@"; }
int_db() { PGPASSWORD="$DB_INTEGRACION_PASSWORD" psql -XAt -h 127.0.0.1 -p 15477 -U integracion_user "$@"; }
ref_db -d db_refuerzos -c 'SELECT current_database(), current_user'
int_db -d db_integracion -c 'SELECT current_database(), current_user'
ref_db -d db_refuerzos -c "SELECT id, solicitante_id, estudiante_academico_id, asignatura_id, docente_id, estado FROM solicitudes_refuerzo WHERE id=$id"
ref_db -d db_refuerzos -c "SELECT exchange, routing_key, fecha_publicacion, mensaje FROM outbox_refuerzos WHERE solicitud_id=$id"
correlacion=$(ref_db -d db_refuerzos -c "SELECT correlacion_id FROM outbox_refuerzos WHERE solicitud_id=$id")
int_db -d db_integracion -c "SELECT operacion, resultado FROM consultas_integracion WHERE correlacion_id='$correlacion' ORDER BY id"
ref_db -d db_integracion -c 'SELECT 1' # Debe fallar con falta de CONNECT.
int_db -d db_refuerzos -c 'SELECT 1'  # Debe fallar con falta de CONNECT.
```

Para las pruebas de fallo de persistencia se utilizó **exclusivamente el clúster aislado**: se renombró temporalmente `solicitudes_refuerzo` para comprobar los dos GET y se restauró enseguida. Para probar el rollback, se añadió temporalmente `CHECK (false) NOT VALID` a `outbox_refuerzos`; el alta devolvió `503`, la restricción se retiró y los conteos de solicitudes y Outbox conservaron sus valores. El evento EVT01 quedó pendiente, con `causacionId` y `programacion` nulos, y con los destinatarios locales del docente y del solicitante. No se verificó publicación.

## Compose y coordinación

`docker compose -p sgra77-aislado --env-file /tmp/opencode/sgra77/repro.env config --quiet` valida la configuración con las variables generadas. La verificación funcional sigue bloqueada aquí por el permiso del socket. La revisión estática confirmó que los datasources apuntan a `postgres:5432` con sus propios usuarios y contraseñas y que los Dockerfiles instalan `curl` en las imágenes finales. Para un equipo con Docker disponible, ejecutar `docker compose -p sgra77-aislado --env-file /tmp/opencode/sgra77/repro.env up -d --build --wait`. Hasta #78, usar `docker compose ... exec -T servicio-refuerzos curl` con `http://127.0.0.1:8081` dentro del contenedor, obteniendo primero el JWT del Gateway en el puerto `8080`.

Pendientes: #78 debe incorporar las rutas públicas de solicitudes con la autorización y el reenvío existentes; infraestructura debe comprobar el recorrido en contenedores y coordinar RabbitMQ. #109 debe reproducirlo de forma independiente. La evidencia sirve de insumo para #79.
