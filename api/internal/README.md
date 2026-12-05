# Contratos REST internos

`openapi.yaml` es la fuente del contrato interno. La base
`/api/v1/interno` es relativa a cada servicio propietario y no se publica en
el Gateway. Las 21 operaciones están planificadas; las descripciones
identifican a sus consumidores autorizados. La seguridad interna queda
pendiente de R07. Los comandos y eventos no son rutas REST.

`GET /reservas/{solicitudReservaId}` consulta en MS02 el estado autoritativo
por UUID, incluso antes de que exista una reserva efectiva. MS01 también
puede consultar por sesión y versión para reconciliar resultados cuando no
conoce ese UUID.

Validar y consolidar desde la raíz sin sobrescribir la fuente:

```powershell
$bundleInterno = Join-Path ([System.IO.Path]::GetTempPath()) 'sgra-openapi-interno.bundle.yaml'
npx @redocly/cli@2.87.0 lint --extends spec api/internal/openapi.yaml
npx @redocly/cli@2.87.0 bundle api/internal/openapi.yaml --output $bundleInterno
npx @redocly/cli@2.87.0 lint --extends spec $bundleInterno
```
