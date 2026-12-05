# SGRA — Proyecto Fin de Curso, Aplicaciones Distribuidas

**Estado:** E2 en curso. Se dispone de dos servicios comunicados mediante REST, un API Gateway con autenticación JWT, limitación de solicitudes, manejo de errores y despliegue mediante Docker Compose. La persistencia funcional de los microservicios se encuentra en desarrollo.

**Proyecto:** Sistema de Gestión de Refuerzo Académico (SGRA).  
**Equipo:** Lombeida Escaleras Bryan Humberto; Coronel Gomez Khriz Alexander; Zambrano Parraga Luis Mario; Toaquiza Zambrano Belinda Betzabeth.
**Asignatura:** Aplicaciones Distribuidas.  
**Roles oficiales:** Khriz Coronel, Líder de Desarrollo; Bryan Lombeida, Arquitecto; Belinda Toaquiza, Responsable de Documentación; Mario Zambrano, Responsable de Calidad.


**Facultad:** Facultad de Ciencias de la Computación.

**Carrera y curso:** Ingeniería de Software, séptimo semestre, paralelo A.

**Período académico:** REGULAR 2026–2027 SPA.

**Fecha de entrega E1:** 21 de noviembre de 2026.

**Repositorio:** https://github.com/Yukisan-uwo/PFC-SGRA

**Carátula para el SGA:** [PDF de una página](docs/caratula-e1.pdf). Comparte datos y diseño con la portada del informe mediante `docs/datos-portada.tex` y `docs/portada.tex`. Para regenerarla desde `docs/`, ejecutar `pdflatex -interaction=nonstopmode -halt-on-error caratula-e1.tex`.

## Estructura

- `docs/main.tex`: portada, preámbulo, configuración y enlaces a las secciones.
- `docs/secciones/`: apartados 2 al 17 de E1; cada integrante edita los archivos asignados.
- `docs/referencias/referencias.bib`: referencias reales para `biblatex` + `biber`.
- `docs/adr/`: registros de decisiones arquitectónicas en Markdown. ADR-000 está aprobado para el alcance, las tecnologías y los datos críticos del SGRA; ADR-001 continúa propuesto y ADR-002 está aceptado para la comunicación síncrona REST/HTTP JSON.
- `docs/diagramas/`: bocetos C4 en `preliminares/` y editables de contexto y contenedores en `formales/`.
- `docs/figuras/`: exportaciones de los diagramas C4 incluidas en el informe.
- `src/`: código de los dos servicios implementados y comunicados para el esqueleto E1.
- `evidencias/`: acta o encuesta, sesiones de diseño, capturas y demás evidencias auténticas.
- `gateway/`: API Gateway, autenticación JWT, enrutamiento y políticas de acceso.
- `api/`: contrato OpenAPI 3, operaciones por dominio y componentes reutilizables.
- `docker/`: configuración e inicialización de PostgreSQL.
- `docker-compose.yml`: despliegue de servicios, redes, volúmenes y healthchecks.
- `.env.example`: variables necesarias para configurar el entorno local.
- `BITACORA.md`: registro de sesiones reales, decisiones y problemas del equipo.

## Semana 6 — GA-TL-03-SUM: OpenAPI 3

Contratos API REST elaborados individualmente por los integrantes del equipo.

| Integrante | Carpeta individual |
|---|---|
| Zambrano Parraga Luis Mario | [GA-TL-03-SUM](docs/api/mario-zambrano/semana-06-ga-tl-03-sum/) |
| Lombeida Escaleras Bryan Humberto | [GA-TL-03-SUM](docs/api/bryan-lombeida/semana-06-ga-tl-03-sum/) |
| Coronel Gomez Khriz Alexander | Pendiente |
| Toaquiza Zambrano Belinda Betzabeth | [GA-TL-03-SUM](docs/api/belinda-toaquiza/semana-06-ga-tl-03-sum/) |

## Compilar el documento

Requiere una distribución LaTeX con `pdflatex` y `biber`. Desde la carpeta `docs/`:

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Al finalizar se genera `docs/main.pdf`. El [informe compilado de E1](docs/main.pdf) está versionado. En Overleaf, seleccionar `docs/main.tex` como archivo principal y usar pdfLaTeX/Biber.


## Ejecución de E2 mediante Docker Compose

### Requisitos

- Git.
- Docker Engine o Docker Desktop con Docker Compose.
- PowerShell 7.
- Conexión a Internet para la primera construcción de las imágenes.

Java 21 y Maven se encuentran incluidos en las etapas de construcción de los Dockerfiles.

### Preparar el entorno

Clonar el repositorio:

```powershell
git clone https://github.com/Yukisan-uwo/PFC-SGRA.git
cd PFC-SGRA
```

Generar las variables locales a partir de `.env.example`. Si ya existe un archivo `.env`, se conservan las credenciales configuradas y se añaden únicamente las variables faltantes.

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
        if ($nombre -eq "SGRA_JWT_SECRET") {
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

No publicar el archivo `.env` ni modificar las contraseñas de PostgreSQL sin considerar las credenciales almacenadas en el volumen existente.

### Iniciar los contenedores

Desde la raíz del repositorio:

```powershell
docker compose config --quiet
docker compose up -d --build --wait
docker compose ps
```

Se espera que los cuatro contenedores se encuentren saludables.

| Componente | Puerto | Acceso |
|---|---:|---|
| API Gateway | 8080 | Local |
| Refuerzos | 8081 | Red interna |
| Académico | 8082 | Red interna |
| PostgreSQL | 5432 | Red de datos |

### Comprobar el Gateway

```powershell
curl.exe -i http://127.0.0.1:8080/actuator/health
```

Resultado esperado: HTTP 200 y estado UP.

### Iniciar sesión

La cuenta estudiante.demo corresponde exclusivamente a la demostración.

```powershell
$password = (Get-Content .env | Where-Object {
    $_ -match '^SGRA_DEMO_PASSWORD='
}) -replace '^SGRA_DEMO_PASSWORD=', ''

$body = @{
    usuario = "estudiante.demo"
    contrasena = $password
} | ConvertTo-Json

$sesion = Invoke-RestMethod `
    -Method Post `
    -Uri "http://127.0.0.1:8080/api/v1/sesiones" `
    -ContentType "application/json" `
    -Body $body

$token = $sesion.accessToken

$sesion | Select-Object tokenType, expiresIn
```

El token tiene una vigencia de 900 segundos.

### Consultar una asignatura

```powershell
curl.exe -i -H "Authorization: Bearer $token" http://127.0.0.1:8080/api/v1/demo/asignaturas/1
```

Resultado esperado: HTTP 200.

### Comprobar el rechazo sin autenticación

```powershell
curl.exe -i http://127.0.0.1:8080/api/v1/demo/asignaturas/1
```

Resultado esperado: HTTP 401.

### Resultados de las pruebas

| Escenario | HTTP obtenido |
|---|---:|
| Consulta autenticada | 200 |
| Token ausente, inválido o expirado | 401 |
| Permisos insuficientes | 403 |
| Límite de solicitudes alcanzado | 429 |
| Respuesta HTTP inválida | 502 |
| Servicio no disponible | 503 |
| Tiempo de espera agotado | 504 |
| Recuperación del servicio | 200 |

El Gateway permite cinco solicitudes de inicio de sesión por minuto y 60 consultas autenticadas por minuto.

### Contrato OpenAPI

- [Contrato modular](api/openapi-root.yaml).
- [Contrato consolidado](api/openapi.yaml).

Para validar y regenerar el contrato se requiere Node.js y NPM.

```powershell
npx --yes @redocly/cli@2.87.0 lint api/openapi-root.yaml --extends=spec
npx --yes @redocly/cli@2.87.0 bundle api/openapi-root.yaml -o api/openapi.yaml
npx --yes @redocly/cli@2.87.0 lint api/openapi.yaml --extends=spec
```

### Evidencias de E2

- [Contenerización y PostgreSQL](evidencias/E2/contenerizacion/).
- [Gateway, seguridad y OpenAPI](evidencias/E2/gateway/).
- [Bitácora de actividades](BITACORA.md).

### Detener el entorno

```powershell
docker compose down
```

Este comando elimina los contenedores y las redes del proyecto, conservando el volumen de PostgreSQL. No utilizar la opción `-v` si se desea conservar los datos.

### Alcance actual

El recorrido inicial utiliza datos sintéticos y demuestra la comunicación autenticada entre los componentes. Las cinco bases privadas se encuentran configuradas, pero la persistencia funcional de los microservicios todavía requiere completar su integración.

## Ejecución del esqueleto de E1 (registro histórico)

### Descripción

Para la Entrega 1 (E1) se implementaron dos servicios independientes que se comunican mediante REST/HTTP con intercambio de datos JSON.

- [`servicio-academico`](src/servicio-academico/): receptor que devuelve una asignatura sintética mediante `GET /api/asignaturas/{id}` en `127.0.0.1:8082`.
- [`servicio-refuerzos`](src/servicio-refuerzos/): emisor que atiende `GET /api/demo/asignaturas/{id}` en `127.0.0.1:8081` y consulta al servicio académico mediante `RestClient`.

Esta implementación demuestra la comunicación entre procesos y el manejo de errores. No incluye base de datos, autenticación ni funcionalidades completas del SGRA.

### Requisitos para ejecutar

- Java JDK 21. Comprobar la versión con `java -version` y, si `JAVA_HOME` está definido, apuntarlo al mismo JDK.
- Conexión a Internet durante el primer arranque si Maven Wrapper o las dependencias aún no están en caché.
- PowerShell en Windows, o una terminal compatible con Maven Wrapper en otro sistema operativo.

En Windows, clona el repositorio en una carpeta con una ruta corta. Un destino con muchos niveles puede superar el límite de longitud al extraer algunos PDF de referencia.

Ambos proyectos utilizan Spring Boot 4.0.10, Spring Web MVC y Maven.
No es necesario instalar Maven globalmente, porque cada servicio incluye Maven Wrapper.

### Configuración

El archivo `application.properties` de cada servicio contiene su configuración local.

**Servicio académico:**

```properties
spring.application.name=servicio-academico
server.port=8082
server.address=127.0.0.1
```

**Servicio de refuerzos:**

```properties
spring.application.name=servicio-refuerzos
server.port=8081
server.address=127.0.0.1
```

El emisor consulta al receptor mediante la dirección
`http://127.0.0.1:8082`.

Esta dirección está definida en
`ConsultaAsignaturaController.java`.

La demostración utiliza la configuración local incluida en cada servicio. Puede ejecutarse sin credenciales, variables de configuración de la aplicación ni conexión a una base de datos.

### Iniciar el servicio académico

Abrir una terminal de PowerShell desde la raíz del repositorio y ejecutar:

```powershell
cd .\src\servicio-academico
.\mvnw.cmd spring-boot:run
```

El proceso debe iniciar en el puerto 8082.

Mantener esta terminal abierta.

### Iniciar el servicio de refuerzos

Abrir una segunda terminal desde la raíz del repositorio y ejecutar:

```powershell
cd .\src\servicio-refuerzos
.\mvnw.cmd spring-boot:run
```

El proceso debe iniciar en el puerto 8081.
Mantener ambas terminales abiertas.

### Comprobar la comunicación

Abrir una tercera terminal y ejecutar:

```powershell
curl.exe -i http://127.0.0.1:8081/api/demo/asignaturas/1
```

El servicio de refuerzos consulta al académico y devuelve:

```json
{"id":1,"nombre":"Asignatura de demostración"}
```

El estado HTTP esperado es `200 OK`.

### Comprobar errores

**Identificador inválido:** `0` y los valores no numéricos producen HTTP 400.

```powershell
curl.exe -i http://127.0.0.1:8081/api/demo/asignaturas/0
```

Resultado esperado: HTTP 400.

```json
{"codigo":"ID_INVALIDO"}
```

**Asignatura inexistente:**

```powershell
curl.exe -i http://127.0.0.1:8081/api/demo/asignaturas/2
```

Resultado esperado: HTTP 404.

```json
{"codigo":"ASIGNATURA_NO_ENCONTRADA"}
```

### Comprobar la indisponibilidad del receptor

1. Detener únicamente el servicio académico mediante `Ctrl + C` en su terminal.
2. Mantener ejecutándose el servicio de refuerzos.
3. Ejecutar:

```powershell
curl.exe -i http://127.0.0.1:8081/api/demo/asignaturas/1
```

Resultado esperado: HTTP 503.

```json
{"codigo":"SERVICIO_ACADEMICO_NO_DISPONIBLE"}
```

Reiniciar el servicio académico y repetir la consulta. El resultado esperado vuelve a ser HTTP 200, sin reiniciar el servicio de refuerzos.

El cliente HTTP utiliza tiempos de espera de un segundo para conexión y un segundo para lectura. No se ha medido un límite máximo total de latencia.

### Evidencias de ejecución

Las capturas auténticas se encuentran en
`evidencias/Implementacion/`.

- [Evidencia 1: comunicación HTTP 200](evidencias/Implementacion/07-integracion-http-200.png).
- [Evidencia 2: errores HTTP 400 y 404](evidencias/Implementacion/08-integracion-http-400-404.png).
- [Evidencia 3: consulta entre servicios](evidencias/Implementacion/09-integracion-consulta-entre-servicios.png).
- [Registro completo de la integración](evidencias/Implementacion/README-integracion.md).

El registro conserva las pruebas de E1 con PowerShell y `curl.exe`, incluidas las tres capturas, las pruebas complementarias del emisor y una reproducción técnica asistida desde un clon limpio. El responsable de calidad documentó una [reproducción independiente durante E2](evidencias/E2/verificacion-inicial/), vinculada a la [issue #100](https://github.com/Yukisan-uwo/PFC-SGRA/issues/100).

**Comprobación de E2 (2 de diciembre de 2026).** Para la [issue #99](https://github.com/Yukisan-uwo/PFC-SGRA/issues/99), se iniciaron los dos servicios de la revisión `d117830` con JDK 21 y sus Maven Wrapper mediante `spring-boot:run`. Se verificó HTTP 200 en las consultas directa e indirecta, HTTP 400 para `0` y `abc`, HTTP 404 para `2`, HTTP 503 al detener el receptor y HTTP 200 tras reiniciar solo el receptor. La comprobación cubrió el esqueleto de E1 durante su revisión para E2.

### Base reutilizable y adaptaciones para E2

Se pueden reutilizar los dos proyectos Maven, el recorrido de consulta REST, la validación de identificadores y el tratamiento de errores como base de comprobación. El catálogo y el nombre de asignatura que valida el emisor son datos sintéticos de la demostración.

| Aspecto | Estado del esqueleto de E1 y adaptación para E2 |
|---|---|
| Persistencia | El catálogo está codificado en el receptor. El recorrido que se acuerde para E2 requiere persistencia y configuración de acceso a datos. |
| Autenticación y autorización | Los controladores son de acceso local sin credenciales ni verificación de identidad. E2 debe aplicar el acuerdo de seguridad al recorrido. |
| Configuración externa | Los puertos y la interfaz se configuran con Spring Boot. La URL del receptor y los tiempos de espera están en el controlador y requieren parametrización. |
| Comunicación entre contenedores | Los servicios escuchan en `127.0.0.1` y el emisor usa esa misma dirección para el receptor. En contenedores separados, cada instancia tiene su propia interfaz de bucle local. Hay que adaptar la interfaz de escucha y resolver el destino por el nombre del servicio en la red interna. |
| API Gateway | El cliente de E1 accede directamente a refuerzos. En E2 deben definirse las rutas públicas y de servicio interno y comprobar el recorrido a través del Gateway. |

**Versiones por alcance:** la base inicialmente prevista para la API completa del SGRA contemplaba Spring Boot 4.0.3. Los dos servicios implementados para E1, [académico](src/servicio-academico/pom.xml) y [refuerzos](src/servicio-refuerzos/pom.xml), utilizan Spring Boot 4.0.10, Java 21 y Maven. Véase [ADR-000](docs/adr/ADR-000-alcance-reutilizacion-tecnologias.md#tecnologías).

## GitHub Projects y video

- **Tablero de tareas E1/E2:** [PFC-SGRA | Aplicaciones Distribuidas](https://github.com/users/Yukisan-uwo/projects/1/views/6). El estado de las tareas debe verificarse en el tablero antes de la entrega.
- **Video de presentación de E1:** [ver el video grupal](https://youtu.be/m74iTQC4bY4).
- **Repositorio de E1:** https://github.com/Yukisan-uwo/PFC-SGRA. El equipo debe confirmar que esta será la URL única utilizada en las cuatro entregas.

## Código SGRA preexistente (referencia; repositorios aún no definitivos)

- Backend: https://github.com/BelindaTZ/SEG-INF-back-SGRA-Docker
- Frontend: https://github.com/BelindaTZ/SEG-INF-front-SGRA-Docker

Los repositorios anteriores contienen la base funcional de referencia y todavía no están incorporados aquí. El directorio `src/` de este repositorio contiene únicamente los dos servicios del esqueleto E1 descritos arriba; no contiene la API SGRA completa ni su interfaz Angular.

## Evidencia y autoría

El inventario del levantamiento anterior está en [evidencias/levantamiento/E1/README.md](evidencias/levantamiento/E1/README.md). Relaciona los audios, los consentimientos firmados, las transcripciones y una fotografía de validación. El informe incorpora el anexo de evidencias y sus fuentes, vinculados a la [issue #8](https://github.com/Yukisan-uwo/PFC-SGRA/issues/8).

Cada integrante debe tener al menos 4 commits significativos propios e issues asignados/cerrados; el historial debe abarcar al menos 4 días diferentes. Registrar únicamente entrevistas, capturas, pruebas, reuniones, medidas y resultados reales. Los entregables previos FORM-AC-01, FORM-TL-02 y FORM-IC-01 son requisitos para presentar E1.
