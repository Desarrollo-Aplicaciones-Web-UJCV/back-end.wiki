# Aspectos generales
Las url que se encuentran en esta wiki asume que la API se encuentra instalada localmente en la máquina de quien la ejecuta.
# Endpoints
***
### Compras
#### Create
`http://localhost/back-end/api/compras/create.php`<br>
Permite agregar registros para compras. Inserta en las tablas 'compras' y 'detallecompra'. Es necesario enviar a través de un método POST los datos del detalle de la compra junto con el encabezado de esa compra en el mismo objeto.
Ejemplo:
```json
{
    "idProveedor": "1234567890",
    "detalleCompra":[
        {"idProducto": 4, "cantidad":20, "precioCompra":2000.36},
        {"idProducto": 3, "cantidad":12, "precioCompra":195.50}
    ]
}
```
Para realizar la consulta correctamente es necesario enviar a través de los headers de la peticion el token de autenticación. Se puede ver el uso de estos token en [este thread de Stack Overflow](https://stackoverflow.com/questions/49121396/using-authorization-header-in-javascript)