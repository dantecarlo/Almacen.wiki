## Product (Relation local table)
* name [varchar]
* local_id [integer]
* order_id [integer]
* amount [integer]
* id [serial]
* modifiet
* datatime

## Purchase_orders
* product_id [integer]
* provider_id [integer]
* date [date]
* num_bill [integer]
* id [serial]
* num_po [integer]
* modified [timestamp with time zone]
* created [timestamp with time zone]

## Provider (Relation local table)
* id [serial]
* local_id [integer]
* name [varchar]
* address [varchar]
* ruc [integer]
* modifiet
* datatime


## Login (Relation employee table)
* employee_id [integer]
* user [varchar]
* password [password]
* id [serial]
* modifiet
* datatime
