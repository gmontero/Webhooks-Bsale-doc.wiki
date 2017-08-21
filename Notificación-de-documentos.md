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

-**cpnId**, Identificador de la instancia en la cual se generó 
- **resource**, Indicará donde puedes obtener el recurso  que se modificó
- **resourceId**, Identificador único del recurso modificado
- **topic**, 