# pcm_set_context
Switch pointer context to connect with additional instance of Connection Manager.

**IMPORTANT:** Read about [how to manage multiple CM connections](https://github.com/cassiobj/PHP-PCM-Client_7.5_lib/wiki/How-to-connect-multiple-Connection-Manager-Instances)


## Syntax:

pcm_set_context(<pointer>, [DATABASE])

pointer = value between 0 and 15<br>
Database = Database Number

## Returns:

0 = Sucess

## Error Return:

-1

## Basic Example:

<pre>

// if pcm_set_context wasnt set before, the pcm_op will connect automatically using 0 context array position (or pointer)
$xml_ar_items = pcm_op(PCM_OP_AR_GET_BILL_ITEMS, "0 PIN_FLD_POID       POID [0] 0.0.0.1 /account 159593 99\n
0 PIN_FLD_AR_BILLINFO_OBJ   POID [0] 0.0.0.1 /billinfo 156905 220\n
0 PIN_FLD_INCLUDE_CHILDREN    INT [0] 1\n
0 PIN_FLD_STATUS ENUM [0] 6\n");

// operations with items
...
...
...
...

// connecting in invoice CM
pcm_set_context(1, 393217 ); // database number for invoice cm

$xml_invoice = pcm_op(PCM_OP_READ_OBJ, "0 PIN_FLD_POID       POID [0] 0.0.0.1 /invoice 226060 0", 0);

// switching back for main connection
pcm_set_context(0); 

// finishing operations

</pre>