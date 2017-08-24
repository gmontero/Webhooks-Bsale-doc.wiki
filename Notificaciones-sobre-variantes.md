## Estructura JSON

Cada vez que en Bsale  se ejecuta una acción sobre la información asociada a una variante,  recibirás una notificación.
En el caso en el que se cree ua variante  recibirás el siguiente Json
```Json
{
"cpnId":2, 
"resource":"/v2/variants/7079.json", 
"resourceId":"7079", 
"topic":"variant", 
"action":"post", 
"send":1503500856
}
```

En el caso que en bsale se haga una actualización de la información de una variante , recibirás:
```Json
{
"cpnId":2, 
"resource":"/v2/variants/7079.json", 
"resourceId":"7079", 
"topic":"product", 
"action":"put", 
"send":1503500856
}
```

**Es importante que tengas presente que no existirán notificaciones asociadas a acciones del tipo DELETE ya que en Bsale no es posible borrar una variante,  sólo se desactiva, proceso que es informado mediante una notificación "PUT"**

- **cpnId**, Identificador de la instancia en la cual se generó la acción (Empresa) 
- **resource**, Indicará donde puedes obtener el recurso  que se modificó
- **resourceId**, Identificador único de una variante
- **topic**, Información respecto del tipo de recurso modificado, en este caso una variante.
- **action**, Identifica el tipo de acción en este caso son posible sólo acciones POST y PUT 
