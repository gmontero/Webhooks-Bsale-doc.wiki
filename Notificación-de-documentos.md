## Estructura JSON

Cada vez que en Bsale se  genere un documento recibirás una notificación POST a la URL que definiste con la siguiente estructura:
```Json
{
"resource":"/v2/stocks/documents/14417", 
"resourceId":"14417", 
"topic":"document", 
"action":"post", 
"officeId":"2"
}
```

###resource : 