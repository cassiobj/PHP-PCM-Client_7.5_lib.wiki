# pcm_get_poid_db
Retrieve database from complete poid string

## Syntax:

pcm_get_poid_db(<complete poid in string format>)

## Returns:

Long number(poid_db)

## Error Return:

NULL

## Basic Example:

`$db = pcm_get_poid_db("0.0.0.1 /balance_group 158441 0");`<br>
`echo $db;`<br>

Shows:
1

## Other Example:

`$db = pcm_get_poid_db("0.0.6.1 /invoice 43221 0");`<br>
`echo $db;`<br>

Shows:
393217


