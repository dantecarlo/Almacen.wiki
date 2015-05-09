## Product(Relacion con tabla local)
* name [varchar]
* id_local [integer]
* id_order [integer]
* amount [integer]
* id [serial]


## Purchase_orders
* id_products [integer]
* id_provider [integer]
* date [date]
* num_bill [integer]
* id [serial]


## Provider (Relacion con tabla local)
* id [serial]
* id_local [integer]
* name [varchar]
* address [varchar]
* ruc [integer]

## Login(Relacion con tabla empleado)
* id_employee [integer]
* user [varchar]
* password [password]
* id [serial]