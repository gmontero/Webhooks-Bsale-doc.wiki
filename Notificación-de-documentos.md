## Estructura JSON

Cada vez que en Bsale se  genere un documento recibirás una notificación POST a la URL que definiste con la siguiente estructura:
```Json
{
"cpnId": 2,
"resource":"/v2/stocks/documents/14417", 
"resourceId":"14417", 
"topic":"document", 
"action":"post", 
"officeId":"2"
}
```

- **cpnId**, Identificador de la instancia en la cual se generó la acción (Empresa) 
- **resource**, Indicará donde puedes obtener el recurso  que se modificó
- **resourceId**, Identificador único del recurso modificado
- **topic**, Información respecto del tipo de recurso modificado, en este caso un documento.
- **action**, Identifica el tipo de acción en este caso es un POST por lo que se está informando la creación de un documento.
- **officeID**, En esta modificación se agrega el campo officeId, de manera de informar en la llamada de que sucursal se trata, esto para facilitar la identificación si corresponde o no ejecutar alguna tarea.