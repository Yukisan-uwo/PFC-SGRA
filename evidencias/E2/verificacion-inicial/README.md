
# Verificación del esqueleto funcional de E1

**Fecha:** 2 de diciembre de 2026  
**Responsable:** Mario Zambrano — Calidad  
**Issue:** #100  
**Revisión comprobada:** `d117830`

## Entorno de pruebas

- Sistema operativo: Windows 11.
- Java utilizado por Maven: 21.0.9 (Eclipse Adoptium).
- Maven Wrapper: Apache Maven 3.10.1.
- Spring Boot: 4.0.10.
- Terminal: PowerShell.
- Ubicación del clon: `C:\sgra-qa-e2`.

El comando `java -version` mostró Java 25.0.1, mientras
que Maven Wrapper y los servicios utilizaron Java 21.0.9.

## Procedimiento

1. Clonación del repositorio en una ubicación nueva.
2. Comprobación del estado limpio mediante `git status`.
3. Arranque de ambos servicios con `.\mvnw.cmd spring-boot:run`.
4. Ejecución de consultas mediante `curl.exe`.
5. Detención y reinicio del servicio académico.

## Resultados

| Prueba | Esperado | Obtenido |
|---|---:|---:|
| Consulta directa de asignatura 1 | 200 | 200 |
| Consulta mediante refuerzos | 200 | 200 |
| Identificador 0 | 400 | 400 |
| Identificador abc | 400 | 400 |
| Asignatura 2 inexistente | 404 | 404 |
| Servicio académico detenido | 503 | 503 |
| Recuperación del servicio | 200 | 200 |

Los siete casos coincidieron con los resultados esperados.

## Evidencias

| Archivo | Contenido |
|---|---|
| [01](01-clon-limpio-entorno.png) | Clonación y entorno |
| [02](02-arranque-servicio-academico.png) | Arranque del receptor |
| [03](03-arranque-servicio-refuerzos.png) | Arranque del emisor |
| [04](04-comunicacion-servicios-http-200.png) | Comunicación REST |
| [05](05-validacion-errores-http-400-404.png) | Validación de errores |
| [06](06-indisponibilidad-servicio-academico.png) | Dependencia caída |
| [07](07-recuperacion-servicio-academico.png) | Recuperación |
| [08](08-entorno-maven.png) | Versión de Maven y JDK |

## Limitaciones para E2

- Los servicios escuchan únicamente en localhost.
- La dirección del servicio académico está fijada en el código.
- Los datos utilizados son sintéticos y no tienen persistencia.
- No existe autenticación ni API Gateway.
- No se ha implementado un circuit breaker.

Estas limitaciones corresponden al alcance del esqueleto E1
y deberán atenderse durante E2.

## Alcance de la verificación

Las pruebas fueron realizadas personalmente el 2 de diciembre
de 2026 desde un clon limpio del repositorio, siguiendo las
instrucciones de ejecución disponibles en el README principal.
Los siete escenarios comprobados coincidieron con los
resultados esperados.
