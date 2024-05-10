# pcm_get_poid_number
Retrieve id from complete poid string

## Syntax:

pcm_get_poid_number(<complete poid in string format>)

## Returns:

Long number(poid_id0)

## Error Return:

NULL

## Basic Example:

`$id = pcm_get_poid_number("0.0.0.1 /balance_group 158441 0");`<br>
`echo $id;`<br>

158441 
