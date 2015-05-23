## Product (Relation local table)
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
* num_po [integer]

## Provider (Relation local table)
* id [serial]
* id_local [integer]
* name [varchar]
* address [varchar]
* ruc [integer]


## Login (Relation employee table)
* id_employee [integer]
* user [varchar]
* password [password]
* id [serial]