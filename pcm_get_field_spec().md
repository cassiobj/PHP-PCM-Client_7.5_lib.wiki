# pcm_get_field_spec
Retrieve a PIN Field specifiaction into array

## Syntax:

pcm_get_field_spec(<BRM Field in string format>)

## Returns:


Array<br>
(<br>
    [type] => string (type field definition)<br>
    [descr] => string (field description)<br>
    [number] => int (field number)<br>
    [type_number] => int (Number of field type)<br>
    [status] => int (status)<br>
)<br>

<pre>
fiekld type        field number
UNUSED               0
INT                  1
ENUM                 3
STR                  5
BUF                  6
POID                 7
TSTAMP               8
ARRAY                9
SUBSTRUCT           10
OBJ                 11
BINSTR              12
ERR                 13
DECIMAL             14
TIME                15
TEXTBUF             16
ERRBUF              13
</pre>

## Error Return:

NULL

## Basic Example:

`print_r(pcm_get_field_spec("PIN_FLD_CANON_COMPANY"));`<br>


Shows:
<pre>
Array
(
    [type] => STR
    [descr] =>
    [number] => 165
    [type_number] => 0
    [status] => 3
)
</pre>
