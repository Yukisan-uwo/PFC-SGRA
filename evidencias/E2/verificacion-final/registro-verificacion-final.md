
# Verificación integral de calidad — E2

**Responsable:** Mario Zambrano.

**Fecha:** 5 de diciembre de 2026.

**Revisión evaluada:** dc5c5df.

**Issues:** #120, #121 y #117.

## 1. Objetivo

Comprobar la reproducibilidad del informe acumulativo, la coherencia de los artefactos técnicos, la validez de los contratos OpenAPI y el cumplimiento de las condiciones de entrega de E2.

## 2. Entorno de verificación

Las comprobaciones se realizaron desde un clon independiente del repositorio público del SGRA.

| Elemento | Resultado |
|---|---|
| Rama | main |
| Revisión | dc5c5df |
| Sistema operativo | Windows |
| Terminal | PowerShell |
| Estado inicial del repositorio | Limpio |
| Compilador | pdfLaTeX |
| Procesador bibliográfico | Biber |
| Validador OpenAPI | Redocly CLI 2.87.0 |

## 3. Reproducibilidad del informe

Se eliminó el PDF versionado únicamente del clon independiente y se ejecutó la secuencia de compilación documentada en el README.

| Comprobación | Resultado |
|---|---|
| Primera compilación pdfLaTeX | Satisfactoria |
| Procesamiento Biber | Satisfactorio |
| Compilaciones adicionales | Satisfactorias |
| Regeneración de main.pdf | Satisfactoria |
| Páginas generadas | 250 |
| Tamaño del PDF | 27.753.312 bytes |
| Errores de LaTeX detectados | 0 |
| Referencias indefinidas detectadas | 0 |
| Advertencias de Biber | 0 |
| Desbordamientos LaTeX | Detectados |

La regeneración del documento se completó correctamente. Los desbordamientos identificados fueron comunicados a la responsable de documentación para su revisión.

### Verificación posterior a las correcciones

Tras las correcciones de maquetación incorporadas por Belinda en el commit 3db8848, se regeneró nuevamente el informe desde el clon independiente actualizado a la revisión fb743da.

La comprobación realizada a las 20:58 del 5 de diciembre confirmó la generación de 250 páginas, sin desbordamientos, referencias indefinidas, errores de LaTeX ni advertencias de Biber en los registros examinados.

## 4. Validación de OpenAPI

| Contrato | Tiempo de validación | Resultado |
|---|---:|---|
| api/openapi-root.yaml | 109 ms | Válido |
| api/internal/openapi.yaml | 107 ms | Válido |
| api/openapi.yaml | 72 ms | Válido |

Los tres contratos superaron la validación estructural mediante Redocly CLI.

La comprobación se complementa con las pruebas funcionales y de concordancia documentadas previamente en las issues #106 y #109.

## 5. Seguridad del repositorio

| Comprobación | Resultado |
|---|---|
| Archivos sensibles versionados | No encontrados |
| Archivos sensibles en el historial consultado | No encontrados |
| Exclusión de .env | Correcta |
| Exclusión de archivos .key y .pem | Correcta |
| Patrones de tokens y claves privadas | Sin coincidencias |
| Configuración externa de credenciales | Comprobada |

Se revisaron las coincidencias relacionadas con contraseñas y secretos en los archivos de configuración, inicialización de PostgreSQL, seguridad de los microservicios y scripts de Maven.

También se revisó la obtención de las claves JWT y de la contraseña de demostración en el API Gateway.

No se identificaron secretos reales en los archivos examinados.

El alcance de esta comprobación corresponde a una revisión de archivos y patrones conocidos, no a una auditoría exhaustiva de seguridad.

## 6. Coherencia técnica

| Elemento | Resultado |
|---|---|
| Requisitos funcionales principales | 15 |
| Requisitos no funcionales | 6 |
| Microservicios diseñados | 5 |
| Microservicios funcionales | MS01 y MS05 |
| Operaciones REST externas | 70 |
| Operaciones REST internas | 21 |
| Operaciones REST implementadas | 9 |
| Operaciones REST planificadas | 82 |
| Mensajes asíncronos diseñados | 8 |
| Bases privadas | 5 |
| Contenedores saludables comprobados | 5 |
| Redes | 3 |
| Volúmenes persistentes | 2 |

Se conserva la distinción entre la arquitectura objetivo y el alcance funcional de la prueba de concepto.

Los ADR-003, ADR-004 y ADR-005 se encuentran aceptados por el equipo.

RabbitMQ se encuentra operativo como infraestructura. El registro transaccional mediante Outbox está implementado, pero la publicación y el consumo de eventos permanecen planificados.

## 7. Verificación bibliográfica

| Criterio | Resultado |
|---|---:|
| Referencias compiladas | 75 |
| Nuevas referencias respecto de E1 | 39 |
| Artículos de revista | 29 |
| Artículos indexados comprobados | 12 |
| Claves duplicadas | 0 |

Los resultados superan los mínimos bibliográficos establecidos para E2.

La revisión detallada se encuentra en:

[Verificación bibliográfica](../bibliografia/verificacion-referencias.md).

## 8. Evidencias y autoría

Se verificaron las capturas de ejecución, las evidencias de diseño, los aportes individuales y los enlaces a los commits.

Las sesiones de diseño del 2 y 3 de diciembre contienen los participantes identificados y las fechas visibles. Se incluye el bosquejo original elaborado a mano.

Las cuatro contribuciones individuales contienen 56 enlaces a commits cuya autoría fue comprobada.

## 9. Registro de observaciones

| ID | Fecha | Origen | Observación | Artefacto afectado | Prioridad | Responsable | Estado |
|---|---|---|---|---|---|---|---|
| OBS-01 | 05/12/2026 | Revisión interna | Riesgos y contenerización desactualizados | Matriz de riesgos y ADR-005 | Alta | Mario | Resuelta |
| OBS-02 | 05/12/2026 | Revisión interna | Arquitectura y comunicación desactualizadas | Informe y ADR | Alta | Bryan | Resuelta |
| OBS-03 | 05/12/2026 | Revisión interna | Inconsistencia contractual de RF08 y RF15 | OpenAPI y trazabilidad | Alta | Belinda y Bryan | Resuelta |
| OBS-04 | 05/12/2026 | Pruebas de autenticación | Tratamiento de entradas inválidas | API Gateway | Alta | Khriz | Resuelta |
| OBS-05 | 05/12/2026 | Revisión bibliográfica | Referencia registrada sin citar | Bibliografía | Media | Mario | Resuelta |
| OBS-06 | 05/12/2026 | Revisión de evidencias | Fotografías de diseño y bosquejo pendientes | Evidencias de diseño | Alta | Bryan | Resuelta |
| OBS-07 | 05/12/2026 | Compilación independiente | Desbordamientos horizontales y verticales | docs/main.pdf | Alta | Belinda | Resuelta y verificada |
| OBS-08 | 05/12/2026 | Revisión interna | Video pendiente de publicación | Video y README.md | Alta | Khriz y Mario | Publicado y verificado |
| OBS-09 | 05/12/2026 | Grabación | Ausencia del líder de desarrollo | Video de presentación | Alta | Khriz | Salvedad registrada |

## 10. Verificación de condiciones de entrega

| Condición | Estado |
|---|---|
| Repositorio público | Comprobada |
| Estructura del repositorio | Comprobada |
| Regeneración del PDF | Comprobada |
| Validez estructural de OpenAPI | Comprobada |
| Mínimos bibliográficos | Comprobados |
| Evidencias de ejecución | Comprobadas |
| Evidencias de diseño | Revisadas; sesiones virtuales |
| Historial y aportes individuales | Comprobados |
| Archivos sensibles y patrones de secretos | Revisados |
| Presentación final del PDF | Correcciones verificadas |
| Accesibilidad del video | Comprobada |
| Duración del video | 6 minutos y 51 segundos |
| Demostración funcional | Comprobada |
| Participación audiovisual individual | Tres integrantes; ausencia de Khriz registrada |
| PDF de una página para el SGA | Entregado en el SGA |
| Cumplimiento del plazo de entrega | Verificable mediante el historial del repositorio y el registro del SGA |

El video fue publicado en YouTube con visibilidad no listada. Durante la revisión se comprobó la demostración funcional y la ausencia de credenciales visibles.

Debido a la ausencia de Khriz Coronel, Mario Zambrano presentó la demostración correspondiente al líder de desarrollo, respetando la autoría de sus aportes.

## 11. Evidencias de verificación

1. [Clon independiente](01-clon-limpio-final.png).
2. [Regeneración del informe](02-regeneracion-pdf-final.png).
3. [Validación de OpenAPI](03-validacion-openapi-final.png).
4. [Revisión de archivos sensibles](04-verificacion-archivos-sensibles.png).
5. [Revisión de credenciales](05-verificacion-credenciales.png).
6. [Verificación del PDF corregido](06-verificacion-pdf-corregido.png).
7. [Video publicado](07-video-publicado.png).
8. [Video de presentación de E2](https://youtu.be/DcqLFKOAKD8).

## 12. Resultado de la revisión

Se comprobó la reproducibilidad del informe acumulativo, la validez de los contratos OpenAPI y la coherencia de los artefactos técnicos de E2.

Las correcciones de maquetación fueron verificadas mediante una nueva compilación independiente de 250 páginas.

La carátula correspondiente a E2 fue entregada en el SGA y el video de presentación fue publicado y enlazado desde el README.

La revisión técnica y documental concluyó satisfactoriamente dentro del alcance implementado de la prueba de concepto. Se deja constancia de la salvedad relacionada con la participación audiovisual del líder de desarrollo.
