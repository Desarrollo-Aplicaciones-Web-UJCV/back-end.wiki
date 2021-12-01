# Aspectos generales
Las url que se encuentran en esta wiki asume que la API se encuentra instalada localmente en la máquina de quien la ejecuta.

Por implementaciones de seguridad, para realizar las consultas correctamente es necesario enviar a través de los headers de la peticion, el token de autenticación que se obtiene en el login. Se puede ver el uso de estos tokens en [esta pregunta de Stack Overflow](https://stackoverflow.com/questions/49121396/using-authorization-header-in-javascript)

# Endpoints
***
### Usuarios
#### create
`http://localhost/back-end/api/usuarios/create.php`<br>
Crea un nuevo usuario con los datos enviado en el body de una petición POST. Requiere un objeto como el siguiente:
```json
{
    "nombre": "Francklin Marroquin",
    "correo": "francklin.marroquin@ujcv.edu.hn",
    "nombreUsuario": "frankujcv",
    "clave": "frankujcv",
    "idRol": 1
}
 ```
Devuelve un objeto JSON con un código y un mensaje. Como por ejemplo:
```json
{
    "code": 0,
    "data": "El usuario se creo exitosamente."
}
```
El código facilita la evaluación del estado de la respuesta en el front end. Un `"code":0` significa un proceso éxitoso y `"code":1` quiere decir que ocurrió algún tipo de error. 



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
