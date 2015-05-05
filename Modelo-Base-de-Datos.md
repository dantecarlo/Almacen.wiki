## Producto(Relacion con tabla local)
* id_producto
* nombre
* id_local
* id_orden
* cantidad


## Orden de compra
* id_compra
* id_producto
* id_proveedor
* fecha
* num_factura


## Proveedor(Relacion con tabla local)
* id_proveedor
* id_local
* nombre
* direccion
* RUC

## Login(Relacion con tabla empleado)
* id_login
* id_empleado
* usuario
* contraseña