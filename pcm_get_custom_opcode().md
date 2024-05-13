# pcm_get_custom_opcode
Retrieve Custom Opcode number

## Syntax:

pcm_get_custom_opcode(<Custom Opcode Name in string format>)

## Returns:

Number of Opcode

## Error Return:

-1

## Examples:
<pre>
$opcodeNumber = pcm_get_custom_opcode("C_OP_BILL_HISTORY");`
echo $xml_str = pcm_op($opcodeNumber, "0 PIN_FLD_POID       POID [0] 0.0.0.1 /account 159593 99");
</pre>
or
<pre>
echo $xml_str = pcm_op(pcm_get_custom_opcode("C_OP_BILL_HISTORY"), "0 PIN_FLD_POID       POID [0] 0.0.0.1 /account 159593 99");
</pre>
