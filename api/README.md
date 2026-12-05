# Contrato REST del SGRA

Especificación modular OpenAPI 3.0.3 del contrato REST
del SGRA, versión 1.0.0.

Referencias: [#47](https://github.com/Yukisan-uwo/PFC-SGRA/issues/47),
[#48](https://github.com/Yukisan-uwo/PFC-SGRA/issues/48)
y [ADR-003](../docs/adr/ADR-003-descomposicion-microservicios.md).

El contrato distingue las operaciones implementadas en la
prueba de concepto de aquellas correspondientes al diseño
de la arquitectura distribuida.

## Organización

- `openapi-root.yaml`: fuente modular; registra cada ruta y componente mediante `$ref`.
- `paths/`: un mapa de Path Items por dominio. Los mapas inicialmente vacíos no representan endpoints.
- `components/`: modelos compartidos.
- `internal/`: contratos REST no expuestos al Gateway.
- `openapi.yaml`: resultado consolidado autónomo, no editar manualmente.

## Convenciones propuestas

| Elemento | Regla |
| --- | --- |
| Especificación | OpenAPI 3.0.3; contrato 1.0.0; ruta base `/api/v1` |
| Recursos | Español, plural, minúsculas, kebab-case; no repetir `/api/v1` en paths |
| JSON | camelCase; esquemas PascalCase; enumeraciones MAYUSCULAS_CON_GUION_BAJO |
| Operaciones | operationId único, verbo + recurso en camelCase; tags por dominio |
| Métodos | GET lectura; POST creación; PUT reemplazo; PATCH modificación parcial; DELETE eliminación cuando proceda |
| Transiciones | POST sobre recursos de acción como `/solicitudes/{id}/cancelaciones`; validar permisos y estado; no borrar historial |
| Filtros | estado, asignaturaId, docenteId, fechaDesde, fechaHasta según operación; limitar al ámbito autorizado |
| Paginación | page=0, size=20, máximo 100; sort=campo,asc o campo,desc; respuesta content, page, size, totalElements, totalPages |
| Fechas | ISO 8601; date YYYY-MM-DD; date-time RFC 3339 con offset; horas recurrentes locales HH:mm:ss; duración en minutos |
| Errores | RFC 9457, application/problem+json; type, title, status, detail, instance y extensión codigo; no exponer datos sensibles |
| Seguridad | bearerAuth JWT por defecto; security: [] solo si se acuerda acceso público; autorización por dominio |
| Trazabilidad | x-microservicio (MS01–MS05), x-requisitos (lista RF), x-estado-implementacion (planificado o implementado) |

Códigos según operación: 200, 201 (Location cuando corresponda), 204 sin cuerpo, 400 entrada inválida, 401 autenticación, 403 autorización, 404 recurso, 409 conflicto de estado, 422 regla semántica, 429 límite, 500 error inesperado, 502 respuesta inválida del servicio dependiente, 503 indisponibilidad, 504 timeout del Gateway. No declarar códigos sin relación con la operación. En 401 incluir WWW-Authenticate cuando corresponda.

## Ejemplo didáctico (no forma parte del contrato)

En `paths/refuerzos.yaml`, sustituir el mapa vacío por entradas como la siguiente cuando se apruebe la operación. El tipo de identificador y las respuestas son ilustrativos; confirmar con #48 y los requisitos. No copiar como endpoint implementado.

```yaml
'/solicitudes/{id}/cancelaciones':
  post:
    tags: [Refuerzos]
    summary: Cancelar una solicitud
    operationId: cancelarSolicitud
    x-microservicio: MS01
    x-requisitos: [RF03]
    x-estado-implementacion: planificado
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: integer
    responses:
      '204':
        description: Cancelación realizada sin cuerpo de respuesta
      '409':
        $ref: '../components/responses.yaml#/Conflicto'
```

Registrar el Path Item en `openapi-root.yaml`:

```yaml
paths:
  /solicitudes/{id}/cancelaciones:
    $ref: './paths/refuerzos.yaml#/~1solicitudes~1{id}~1cancelaciones'
```

JSON Pointer escapa `/` como `~1` y `~` como `~0`. Las referencias relativas se resuelven desde el archivo que las contiene. Cada componente nuevo debe registrarse también bajo su categoría en el archivo raíz. No fusionar mapas completos mediante `$ref`. El ejemplo es deliberadamente mínimo: completar las respuestas pertinentes, seguridad y ejemplos antes de integrar una operación definitiva.

## Responsabilidades

Bryan: operaciones por dominio; Khriz: autenticación y recorrido funcional, coordinando el archivo de dominio con Bryan; Belinda: raíz, componentes y bundle; Mario: validación independiente. Acordar antes de editar el mismo archivo. Las operaciones internas no se exponen automáticamente al cliente. Los contratos de eventos se documentarán por separado.


## Comprobación inicial del contrato — R05.1

**Fecha:** 3 de diciembre de 2026.

### Entorno utilizado

- Node.js: 26.13.1.
- NPM: 11.20.0.
- Redocly CLI: 2.87.0.
- OpenAPI: 3.0.3.
- Reglas de validación: spec.

### Resultados

| Comprobación | Archivo | Tiempo | Resultado |
| --- | --- | --- | --- |
| Validación modular | `openapi-root.yaml` | 31 ms | Válido |
| Consolidación | `openapi.yaml` | 16 ms | Generado correctamente |
| Validación del consolidado | `openapi.yaml` | 19 ms | Válido |

Las comprobaciones confirmaron la validez de la
estructura inicial y la resolución de las referencias
existentes.

Estos resultados corresponden exclusivamente a R05.1
(#47). La validación del contrato completo y su
concordancia con la implementación corresponden
a R05.6 (#106).


## Componentes reutilizables — R05.2 (#48)

Los componentes representan los modelos de intercambio
del API y no las estructuras internas de persistencia.

| Archivo | Componentes |
| --- | ---: |
| `components/schemas.yaml` | 124 |
| `components/parameters.yaml` | 35 |
| `components/responses.yaml` | 18 |
| `components/examples.yaml` | 9 |
| `components/security-schemes.yaml` | 1 |
| **Total** | **187** |

### Distribución por dominio

- MS01: solicitudes, programación, participación,
  asistencia, cierre, recursos, historial y seguimiento.
- MS02: espacios, reservas, asignaciones y jurisdicciones.
- MS03: cuentas, roles, permisos, autenticación, auditoría,
  respaldos e identidad visual.
- MS04: registros de notificaciones, intentos de envío
  y configuración SMTP.
- MS05: referencias académicas adaptadas, matrículas,
  asignaciones docentes, horarios y ocupación institucional.

### Decisiones de representación

- Identificadores locales: enteros positivos de 64 bits.
- Identificadores académicos: representación adaptada
  mediante MS05, independiente del contrato externo del SGA.
- Estados independientes para refuerzos, reservas,
  participación, respuestas, asistencia y notificaciones.
- Versiones de programación para asociar reservas y
  respuestas individuales al horario correspondiente.
- Paginación reutilizable mediante composición `allOf`.
- Separación de modelos de entrada y salida.
- Transferencia de archivos mediante multipart y
  respuestas binarias para descargas.
- Credenciales de entrada mediante propiedades `writeOnly`.
- Errores planificados conforme a RFC 9457, preservando
  las particularidades de la prueba de concepto.
- Ejemplos construidos exclusivamente con datos sintéticos.

Las restricciones que dependen del estado vigente,
la identidad autenticada, la disponibilidad, las relaciones
entre recursos y el contenido efectivo de los archivos
deben verificarse en los servicios propietarios.

Los modelos institucionales de MS05 están sujetos a
la cobertura del contrato del SGA. Su definición no
acredita la disponibilidad efectiva de dichos datos.

### Validación de R05.2

Fecha: 5 de diciembre de 2026.

Herramienta: Redocly CLI 2.87.0.

```bash
npx @redocly/cli@2.87.0 lint --extends spec api/openapi-root.yaml
npx @redocly/cli@2.87.0 bundle api/openapi-root.yaml --output api/openapi.yaml
npx @redocly/cli@2.87.0 lint --extends spec api/openapi.yaml
```

Resultado: contrato consolidado válido, con una
comprobación final de 75 ms.

La comprobación adicional de nombres superiores no
detectó componentes duplicados en los cinco archivos.

La validación estructural no acredita la implementación
de los modelos ni su concordancia definitiva con las
operaciones de negocio. Estas comprobaciones continúan
en R05.5 (#105) y R05.6 (#106).
