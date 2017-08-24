## Estructura JSON

Cada vez que en Bsale  se ejecuta una acción sobre la información asociada al stock de una variante,  recibirás una notificación.
Es muy importante destacar que en este caso sólo existen notificaciones de actualizaciones de Stock, por lo que la única acción notificada será PUT
```Json
{
"cpnId":2, 
"resource":"/v2/stocks.json?variant=7079&office=1", 
"resourceId":"7079", 
"topic":"stock", 
"action":"put",
 "officeId":"1",
"send":1503500856
}
```

**Es importante que tengas presente que estas notificaciones representan movimientos de entradas y salidas de stock, ya sea por recepción de productos, tomas de inventario, consumos o despachos.**

- **cpnId**, Identificador de la instancia en la cual se generó la acción (Empresa) 
- **resource**, Indicará donde puedes obtener el recurso  que se modificó.
- **resourceId**, Identificador único de una variante  a la cual se le modificó el stock
- **topic**, Información respecto del tipo de recurso modificado, en este caso una stock.
- **action**, Identifica el tipo de acción en este caso son posible sólo acciones POST y PUT 
- **officeId**, identificador de la sucursal en la cual se generó la modificación del stock
