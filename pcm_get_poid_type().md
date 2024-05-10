# pcm_get_poid_type
Retrieve class name or type or complete poid string

## Syntax:

pcm_get_poid_type(<complete poid in string format>)

## Returns:

String(class or type)

## Error Return:

NULL

## Basic Example:

`$type = pcm_get_poid_type("0.0.0.1 /balance_group 158441 0");`<br>
`echo $type;`<br>

/balance_group 
