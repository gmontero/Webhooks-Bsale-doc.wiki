## Obtención del identificador de la instancia o cpnId

Podrán notar en la documentación que cada notificación que se hace incorpora el identificador único de la instancia (cpnId). Este indentificador determina la empresa en la cual se generó la acción que se está informando.
Ahora para poder obtener los datos de la empresa y mapearlos con los asociados a sus aplicaciones pueden utilizar el endpoint de credenciales de la API de bsale, los cuales están disponibles en 

https://credential.bsale.io

El "Endpoint" disponible para obtener los datos básicos es

```
GET /v1/instances/basic/:access_token.json

```
## Parámetros

**_access_token_** : Token de acceso con el cual se harán las llamadas posteriores a los recurso que informaron la acción.

## Ejemplos

* GET ```/v1/instances/basic/d466gsgs287da0ffbe9dd56eb058095fa13hgs772cb0c1d9e.json```


## Respuesta

```json
{
  "id": 129577,
  "code":"11111111-1",
  "name": "Test Sale",
  "state": 0,
  "country": "CL",
  "trial": 0,
  "trialEnd": 1493335314
}
```