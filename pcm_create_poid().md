# pcm_create_poid
Retrieve database from complete poid string

## Syntax:

pcm_create_poid(<database number in long format>, <type ou class>, <id>)

## Returns:

string(complete poid number)

## Error Return:

NULL

## Basic Example:

`echo pcm_create_poid($db, $type, $id);`<br>

Shows:
1

## Other Example:

`$poid = pcm_get_poid_db(393217, "/invoice", -1);`<br>
`echo $poid;`<br>

Shows:
0.0.6.1 /invoice -1


