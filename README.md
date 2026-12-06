# SGRA — Proyecto Fin de Curso

Sistema de Gestión de Refuerzo Académico (SGRA).

**Asignatura:** Aplicaciones Distribuidas.  
**Facultad:** Ciencias de la Computación.  
**Carrera:** Ingeniería de Software.  
**Curso:** Séptimo semestre, paralelo A.  
**Período:** REGULAR 2026–2027 SPA.  
**Entrega:** E2 — 5 de diciembre de 2026.

## Integrantes

| Integrante | Rol |
|---|---|
| Coronel Gomez Khriz Alexander | Líder de Desarrollo |
| Lombeida Escaleras Bryan Humberto | Arquitecto |
| Toaquiza Zambrano Belinda Betzabeth | Responsable de Documentación |
| Zambrano Parraga Luis Mario | Responsable de Calidad |

## Estado del proyecto

La prueba de concepto de E2 cuenta con dos microservicios funcionales, un API Gateway, persistencia independiente en PostgreSQL y un broker RabbitMQ operativo.

El recorrido permite iniciar sesión, consultar información académica, registrar solicitudes individuales de refuerzo y consultar las solicitudes almacenadas.

La arquitectura contempla cinco microservicios. La implementación actual corresponde a Refuerzos (MS01) e Integración Académica (MS05).

## Tecnologías

- Java 21.
- Spring Boot 4.0.10.
- Spring Cloud Gateway Server Web MVC.
- Spring Security y JWT.
- PostgreSQL 17 y Flyway.
- RabbitMQ 4.4.1.
- Maven.
- Docker y Docker Compose.
- OpenAPI 3.0.3.

RabbitMQ se encuentra operativo como infraestructura de mensajería. Actualmente se encuentra implementado el registro transaccional de eventos mediante Transactional Outbox, pero su publicación y consumo mediante RabbitMQ quedan pendientes.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `src/servicio-refuerzos/` | Microservicio de refuerzos académicos |
| `src/servicio-academico/` | Microservicio de integración académica |
| `src/servicio-espacios/` | Plantilla de contenerización de MS02 |
| `src/servicio-identidad/` | Plantilla de contenerización de MS03 |
| `src/servicio-notificaciones/` | Plantilla de contenerización de MS04 |
| `gateway/` | Gateway, autenticación y enrutamiento |
| `api/` | Contratos OpenAPI externos e internos |
| `docker/` | Configuración e inicialización de infraestructura |
| `docs/` | Informe LaTeX, diagramas y ADR |
| `evidencias/` | Capturas y resultados de las pruebas |
| `docker-compose.yml` | Configuración de contenedores |
| `.env.example` | Variables de configuración |
| `BITACORA.md` | Registro de actividades |

## Ejecutar la prueba de concepto de E2

### 1. Requisitos

- Git.
- Docker Desktop o Docker Engine con Docker Compose.
- PowerShell 7.
- Conexión a Internet para construir las imágenes por primera vez.

Los Dockerfiles incluyen Java 21 y Maven en sus etapas de construcción.

### 2. Clonar el repositorio

```powershell
git clone https://github.com/Yukisan-uwo/PFC-SGRA.git
cd PFC-SGRA
```

En Windows se recomienda utilizar una ruta corta para evitar problemas con la longitud de los nombres de archivos.

### 3. Configurar las variables de entorno

Ejecutar desde la raíz del repositorio:

```powershell
if (-not (Test-Path .env)) {
    New-Item -ItemType File .env | Out-Null
}

foreach ($linea in (Get-Content .env.example)) {
    if ($linea -notmatch '^[A-Z_]+=') {
        continue
    }

    $nombre = ($linea -split '=', 2)[0]

    if (-not (Get-Content .env | Where-Object {
        $_ -match "^$nombre="
    })) {
        if ($nombre -in @(
            "SGRA_JWT_SECRET",
            "SGRA_INTERNO_JWT_SECRET"
        )) {
            $valor = [Convert]::ToBase64String(
                [System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32)
            )
        }
        else {
            $valor = [guid]::NewGuid().ToString("N")
        }

        Add-Content .env "$nombre=$valor"
    }
}
```

Este procedimiento conserva las variables existentes y genera únicamente las faltantes.

Si el archivo `.env` ya contiene valores de ejemplo como `CAMBIAR_JWT`, deben reemplazarse por valores válidos antes del arranque.

Las dos claves JWT deben ser independientes. No publicar el archivo `.env`, las contraseñas ni los tokens generados durante las pruebas.

Si existe un volumen PostgreSQL previamente inicializado, conservar sus credenciales.

### 4. Iniciar los contenedores

```powershell
docker compose config --quiet
docker compose up -d --build --wait
docker compose ps
```

Los cinco contenedores deben alcanzar el estado `healthy`.

| Componente | Puerto | Acceso |
|---|---:|---|
| API Gateway | 8080 | Local |
| MS01 - Refuerzos | 8081 | Red interna |
| MS05 - Integración Académica | 8082 | Red interna |
| PostgreSQL | 5432 | Red de datos |
| RabbitMQ | 5672 | Red de mensajes |

Únicamente el puerto del Gateway se publica en el equipo anfitrión.

#### Redes de Docker

| Red | Componentes | Interna |
|---|---|---|
| `sgra-interna` | Gateway, Académico y Refuerzos | No |
| `sgra-datos` | PostgreSQL, Académico y Refuerzos | Sí |
| `sgra-mensajes` | Refuerzos y RabbitMQ | Sí |

#### Volúmenes persistentes

| Volumen | Finalidad |
|---|---|
| `datos-postgres` | Persistencia de las bases de datos |
| `datos-rabbitmq` | Persistencia del estado del broker |

#### Comprobar RabbitMQ

```powershell
docker compose exec -T rabbitmq rabbitmq-diagnostics -q check_running
docker compose exec -T rabbitmq rabbitmq-diagnostics -q check_port_listener 5672
docker compose exec -T rabbitmq rabbitmqctl list_vhosts
```

El broker debe encontrarse operativo, escuchar en el puerto 5672 y disponer del virtual host `sgra`.

### 5. Comprobar el Gateway

```powershell
curl.exe -i http://127.0.0.1:8080/actuator/health
```

Resultado esperado: HTTP 200 y estado UP.

### 6. Iniciar sesión

Se utiliza la cuenta sintética `estudiante.demo`.

```powershell
$password = (Get-Content .env | Where-Object {
    $_ -match '^SGRA_DEMO_PASSWORD='
}) -replace '^SGRA_DEMO_PASSWORD=', ''

$body = @{
    usuario = "estudiante.demo"
    contrasena = $password
} | ConvertTo-Json

$base = "http://127.0.0.1:8080/api/v1"

$sesion = Invoke-RestMethod `
    -Method Post `
    -Uri "$base/sesiones" `
    -ContentType "application/json" `
    -Body $body

$token = $sesion.accessToken

$sesion | Select-Object tokenType, expiresIn
```

El token tiene una vigencia de 900 segundos.

### 7. Consultar las opciones académicas

```powershell
curl.exe -i `
    -H "Authorization: Bearer $token" `
    "$base/solicitudes/opciones-academicas"
```

Resultado esperado: HTTP 200 con las asignaturas disponibles y sus asignaciones docentes.

Para comprobar el rechazo sin autenticación:

```powershell
curl.exe -i "$base/solicitudes/opciones-academicas"
```

Resultado esperado: HTTP 401.

### 8. Registrar una solicitud de refuerzo

```powershell
$solicitud = @{
    asignaturaId = 15
    motivo = "Necesito reforzar conocimientos de algoritmos."
    tipoSesion = "INDIVIDUAL"
    modalidadPreferida = "PRESENCIAL"
    horarioPreferencia = @{
        fecha = (Get-Date).AddDays(1).ToString("yyyy-MM-dd")
        horaInicio = "14:00:00"
        horaFin = "15:00:00"
    }
} | ConvertTo-Json -Depth 5

$archivo = Join-Path $env:TEMP "sgra-solicitud.json"
$solicitud | Set-Content $archivo -Encoding utf8NoBOM

curl.exe -i -X POST `
    -H "Authorization: Bearer $token" `
    -F "solicitud=<$archivo;type=application/json" `
    "$base/solicitudes"
```

Resultado esperado: HTTP 201, identificador de la solicitud y estado `PENDIENTE`.

La respuesta incluye la cabecera `Location` con la ruta del recurso registrado.

### 9. Consultar la solicitud

Sustituir el identificador por el devuelto en el paso anterior.

```powershell
$id = 1

curl.exe -i `
    -H "Authorization: Bearer $token" `
    "$base/solicitudes/$id"
```

Resultado esperado: HTTP 200.

### 10. Consultar el listado de solicitudes

```powershell
curl.exe -i `
    -H "Authorization: Bearer $token" `
    "$base/solicitudes?page=0&size=20"
```

Resultado esperado: HTTP 200 con el listado paginado de solicitudes propias.

Si el token ha expirado, repetir el inicio de sesión.

## Persistencia

Los microservicios utilizan bases privadas dentro de una misma instancia PostgreSQL.

| Microservicio | Base de datos | Estado |
|---|---|---|
| MS01 - Refuerzos | `db_refuerzos` | Funcional |
| MS02 - Espacios | `db_espacios` | Preparada |
| MS03 - Identidad | `db_identidad` | Preparada |
| MS04 - Notificaciones | `db_notificaciones` | Preparada |
| MS05 - Integración Académica | `db_integracion` | Funcional |

Cada base dispone de credenciales independientes.

Para verificar la solicitud registrada:

```powershell
docker compose exec -T postgres psql `
    -U sgra_admin -d db_refuerzos `
    -c "SELECT id, solicitante_id, asignatura_id, docente_id, estado FROM solicitudes_refuerzo WHERE id=$id;"
```

Para consultar el evento almacenado en Outbox:

```powershell
docker compose exec -T postgres psql `
    -U sgra_admin -d db_refuerzos `
    -c "SELECT solicitud_id, exchange, routing_key, fecha_publicacion, correlacion_id FROM outbox_refuerzos WHERE solicitud_id=$id;"
```

La fecha de publicación permanece nula mientras no se encuentre implementado el envío mediante RabbitMQ.

Estas consultas utilizan el usuario administrador únicamente para inspeccionar el entorno local de prueba.

### Verificar la persistencia después del reinicio

```powershell
docker compose restart servicio-academico servicio-refuerzos
docker compose up -d --wait

curl.exe -i `
    -H "Authorization: Bearer $token" `
    "$base/solicitudes/$id"
```

La solicitud registrada debe permanecer disponible.

## Seguridad y limitación de solicitudes

El Gateway verifica los tokens JWT y exige el rol ESTUDIANTE para acceder a las operaciones implementadas de Refuerzos.

La comunicación entre MS01 y MS05 utiliza un JWT interno independiente.

| Operación | Límite |
|---|---|
| Inicio de sesión | 5 solicitudes por minuto por IP |
| Operaciones autenticadas de Refuerzos | 60 solicitudes por minuto por usuario |

El límite de 60 solicitudes es compartido entre las consultas y el registro de solicitudes.

Para comprobarlo, ejecutar la siguiente prueba al inicio de una nueva ventana del limitador, sin otras consultas del mismo usuario:

```powershell
$resultados = 1..65 | ForEach-Object {
    curl.exe -s -o NUL -w "%{http_code}" `
        -H "Authorization: Bearer $token" `
        "$base/solicitudes/$id"
}

$resultados | Group-Object | Select-Object Name, Count
```

Durante la prueba del 5 de diciembre se obtuvieron 60 respuestas HTTP 200 y 5 respuestas HTTP 429.

## Resultados de E2

| Escenario | Resultado obtenido |
|---|---|
| Arranque de contenedores | 5 saludables |
| Validación de Docker Compose | Código 0 |
| Segmentación de redes | 3 redes verificadas |
| Volúmenes persistentes | 2 volúmenes verificados |
| Funcionamiento de RabbitMQ | Correcto |
| Puerto AMQP 5672 | Activo |
| Virtual host `sgra` | Disponible |
| Consulta académica autenticada | HTTP 200 |
| Consulta académica sin token | HTTP 401 |
| Registro de solicitud | HTTP 201 |
| Consulta individual | HTTP 200 |
| Listado paginado | HTTP 200 |
| Persistencia en Refuerzos | Correcta |
| Registro en Outbox | Correcto |
| Correlación con Integración Académica | Correcta |
| Consulta después del reinicio | HTTP 200 |
| Superación del límite de solicitudes | HTTP 429 |
| Persistencia tras recrear PostgreSQL | Correcta |
| Persistencia del vhost de prueba de RabbitMQ | Correcta |
| Limpieza de datos temporales | Correcta |
| Login con campos obligatorios ausentes | HTTP 400 |
| Login con JSON inválido | HTTP 400 |
| Login con credenciales incorrectas | HTTP 401 |
| Regresión de autenticación válida | HTTP 200 |

Las pruebas iniciales del Gateway del 4 de diciembre también incluyen respuestas HTTP 403, 502, 503 y 504 ante los escenarios correspondientes.

Las pruebas de infraestructura realizadas el 5 de diciembre confirmaron la conservación de los datos de prueba de PostgreSQL y de la configuración de RabbitMQ después de recrear los contenedores.

Durante la revisión final de autenticación del 5 de diciembre se corrigió el tratamiento de entradas inválidas. Las solicitudes incompletas o con JSON inválido devuelven `SOLICITUD_INVALIDA` (400), mientras que las credenciales incorrectas devuelven `CREDENCIALES_INVALIDAS` (401).

El Gateway distingue las respuestas `NO_AUTENTICADO` (401), `RESPUESTA_DEPENDENCIA_INVALIDA` (502), `SERVICIO_NO_DISPONIBLE` (503) y `TIMEOUT_GATEWAY` (504).

Las pruebas de regresión confirmaron el funcionamiento del inicio de sesión válido y de las consultas protegidas.

Las evidencias de estas comprobaciones se encuentran en `evidencias/E2/`. Las correcciones de autenticación y la validación posterior de OpenAPI corresponden a las capturas 32 a 35 de `evidencias/E2/gateway/`.

## Contrato OpenAPI

- [Contrato modular](api/openapi-root.yaml).
- [Contrato consolidado](api/openapi.yaml).
- [Contrato interno](api/internal/openapi.yaml).

| Contrato | Implementadas en PoC | Planificadas |
|---|---:|---:|
| Externo | 6 | 64 |
| Interno | 3 | 18 |
| Total | 9 | 82 |

Las operaciones marcadas como implementadas corresponden al alcance de la prueba de concepto, no a la funcionalidad completa del sistema.

Para validar y regenerar el contrato se requiere Node.js y NPM.

```powershell
npx --yes @redocly/cli@2.87.0 lint api/openapi-root.yaml --extends=spec
npx --yes @redocly/cli@2.87.0 lint api/internal/openapi.yaml --extends=spec
npx --yes @redocly/cli@2.87.0 bundle api/openapi-root.yaml -o api/openapi.yaml
npx --yes @redocly/cli@2.87.0 lint api/openapi.yaml --extends=spec
```

## Detener el entorno

```powershell
docker compose down
```

Este comando elimina los contenedores y las redes del proyecto, conservando los volúmenes de PostgreSQL y RabbitMQ.

No utilizar `docker compose down -v` si se desea conservar la información persistente.

## Alcance de la prueba de concepto

La implementación actual utiliza datos sintéticos y permite comprobar la integración, autenticación, persistencia y comunicación REST entre los dos microservicios funcionales.

Quedan pendientes para las siguientes etapas:

- Implementación funcional de los tres microservicios restantes.
- Integración con una fuente académica institucional real.
- Solicitudes grupales y archivos adjuntos.
- Programación y gestión completa de refuerzos.
- Publicación y consumo de mensajes mediante RabbitMQ.
- Evaluación de mecanismos adicionales de resiliencia.

## Documentación

- [Código fuente del informe](docs/main.tex).
- [Informe PDF versionado](docs/main.pdf).
- [Decisiones arquitectónicas](docs/adr/).
- [Diagramas](docs/diagramas/).
- [Bitácora](BITACORA.md).

### Compilar el informe

Desde el directorio `docs/`, ejecutar:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

En Overleaf seleccionar `docs/main.tex` como documento principal y utilizar pdfLaTeX y Biber.

## Semana 6 — GA-TL-03-SUM: OpenAPI 3

| Integrante | Carpeta individual |
|---|---|
| Mario Zambrano | [GA-TL-03-SUM](docs/api/mario-zambrano/semana-06-ga-tl-03-sum/) |
| Bryan Lombeida | [GA-TL-03-SUM](docs/api/bryan-lombeida/semana-06-ga-tl-03-sum/) |
| Khriz Coronel | Pendiente de incorporar |
| Belinda Toaquiza | [GA-TL-03-SUM](docs/api/belinda-toaquiza/semana-06-ga-tl-03-sum/) |

## Evidencias

- [Contenerización y PostgreSQL](evidencias/E2/contenerizacion/).
- [Gateway y recorrido funcional](evidencias/E2/gateway/).
- [Pruebas de MS01 y MS05](evidencias/E2/recorrido-ms01-ms05/).
- [Verificación inicial](evidencias/E2/verificacion-inicial/).
- [Verificación bibliográfica](evidencias/E2/bibliografia/).
- [Levantamiento de información E1](evidencias/levantamiento/E1/README.md).
- [Verificación final de Docker Compose, RabbitMQ y persistencia](evidencias/E2/ejecucion/).

## Entrega 1 — Registro histórico

En E1 se implementaron dos servicios comunicados mediante REST sobre HTTP con JSON, utilizando un catálogo sintético sin autenticación ni persistencia.

El esqueleto permitió comprobar los escenarios HTTP 200, 400, 404 y 503, así como la recuperación de la comunicación después de reiniciar el servicio académico.

- [Revisión histórica del esqueleto](https://github.com/Yukisan-uwo/PFC-SGRA/tree/d117830bb933bfbf14b8f8aef05af7695349b4cc).
- [Evidencias de E1](evidencias/Implementacion/).
- [Carátula de E1](docs/caratula-e1.pdf).
- [Video de presentación de E1](https://youtu.be/m74iTQC4bY4).

La prueba de concepto de E2 amplía este esqueleto con autenticación, Gateway y persistencia.

## Código SGRA de referencia

- Backend: https://github.com/BelindaTZ/SEG-INF-back-SGRA-Docker
- Frontend: https://github.com/BelindaTZ/SEG-INF-front-SGRA-Docker

Estos repositorios corresponden a la base funcional de referencia. La prueba de concepto de E2 no incorpora todavía la API completa ni la interfaz Angular.

## Seguimiento del proyecto

- [Repositorio principal](https://github.com/Yukisan-uwo/PFC-SGRA).
- [GitHub Projects](https://github.com/users/Yukisan-uwo/projects/1/views/6).
- [Video de presentación de E2](https://youtu.be/DcqLFKOAKD8).
- [Registro integral de verificación de calidad](evidencias/E2/verificacion-final/registro-verificacion-final.md).
