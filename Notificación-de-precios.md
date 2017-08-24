## Estructura JSON

Cada vez que en Bsale  se ejecuta una acción sobre la información asociada a la modificación del precio de una variante,  recibirás una notificación.
Es muy importante destacar que en este caso sólo existen notificaciones de actualizaciones de precio, por lo que la única acción notificada será PUT
```Json
{
"cpnId":2, 
"resource":"/v2/price_lists/2/details.json?variant=7079", 
"resourceId":"7079", 
"topic":"price", 
"action":"put",
 "officeId":"2",
"send":1503500856
}
```
**Se debe tener presente que bsale maneja los precios en listas de precio, es decir una misma variante puede tener diferentes precios.**

- **cpnId**, Identificador de la instancia en la cual se generó la acción (Empresa) 
- **resource**, Indicará donde puedes obtener el recurso  que se modificó.
- **resourceId**, Identificador único de una variante  a la cual se le modificó el precio
- **topic**, Información respecto del tipo de recurso modificado, en este caso un precio.
- **action**, Identifica el tipo de acción en este caso son posible sólo acciones PUT 
- *priceListId**, identificador de la lista de precios que fue modificada
