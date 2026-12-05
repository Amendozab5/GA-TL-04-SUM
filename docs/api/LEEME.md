# API del Servicio de Incidencias (SVC-INC)

Contrato OpenAPI 3.0.3 y colección de pruebas del microservicio que atiende el proceso central de SGIRI: alta, consulta, cambio de estado y asignación de incidencias.

| Archivo | Contenido |
|---|---|
| [`openapi.yaml`](openapi.yaml) | Contrato del `SVC-INC` con los cinco endpoints, JWT y formato único de error |
| [`GA-TL-04-coleccion.postman_collection.json`](GA-TL-04-coleccion.postman_collection.json) | Colección con las cinco solicitudes y sus ejemplos |
| [`GA-TL-04-entorno.postman_environment.json`](GA-TL-04-entorno.postman_environment.json) | Entorno con `base_url` y `token` |

## Validar el contrato

Abrir en Swagger Editor:

```text
https://editor.swagger.io/?url=https://raw.githubusercontent.com/Amendozab5/GA-TL-04-SUM/main/docs/api/openapi.yaml
```

La captura de la validación, con fecha y hora del sistema, está en [`evidencias/swagger/GA-TL-04-validacion-openapi.png`](../../evidencias/swagger/GA-TL-04-validacion-openapi.png).

## Importar la colección

1. En Postman, **Import** y seleccionar el archivo de la colección y el del entorno.
2. Elegir el entorno **GA-TL-04 · Incidencias · Sandbox**.
3. Las solicitudes usan `{{base_url}}` y el token Bearer `{{token}}`.

Los ejemplos guardados son los mismos de `openapi.yaml`; se generaron a partir de sus `examples`.
