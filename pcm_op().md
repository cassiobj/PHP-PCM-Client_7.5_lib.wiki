# pcm_op
Function to call a opcode

## Syntax:

pcm_op(< opcode_numer or definition >, < flist in string format >, [PCM_FLAG])

## Returns:

String XML format Ex:


`<?xml version="1.0" encoding="UTF-8" standalone="yes"?>`<br>
`<PCM_CLIENT>`<br>
`        <PIN_FLD_POID>0.0.0.1 /search -1 0</PIN_FLD_POID>`<br>
`        <PIN_FLD_RESULTS elem="0">`<br>
`                <PIN_FLD_POID>0.0.0.1 /item/misc 157417 20</PIN_FLD_POID>`<br>
`                <PIN_FLD_ITEM_NO>B1-2,1</PIN_FLD_ITEM_NO>`<br>
`                <PIN_FLD_NAME>Usage</PIN_FLD_NAME>`<br>
`                <PIN_FLD_ITEM_TOTAL>1587.3</PIN_FLD_ITEM_TOTAL>`<br>
`                <PIN_FLD_DUE>0</PIN_FLD_DUE>`<br>
`                <PIN_FLD_TRANSFERED>0</PIN_FLD_TRANSFERED>`<br>
`                <PIN_FLD_ADJUSTED>0</PIN_FLD_ADJUSTED>`<br>
`                <PIN_FLD_DISPUTED>0</PIN_FLD_DISPUTED>`<br>
`                <PIN_FLD_RECVD>0</PIN_FLD_RECVD>`<br>
`                <PIN_FLD_WRITEOFF>-1587.3</PIN_FLD_WRITEOFF>`<br>
`                <PIN_FLD_EFFECTIVE_T>1672557760</PIN_FLD_EFFECTIVE_T>`<br>
`                <PIN_FLD_ACCOUNT_OBJ>0.0.0.1 /account 159593 0</PIN_FLD_ACCOUNT_OBJ>`<br>
`                <PIN_FLD_BILLINFO_OBJ>0.0.0.1 /billinfo 156905 0</PIN_FLD_BILLINFO_OBJ>`<br>
`                <PIN_FLD_AR_BILLINFO_OBJ>0.0.0.1 /billinfo 156905 0</PIN_FLD_AR_BILLINFO_OBJ>`<br>
`                <PIN_FLD_SERVICE_OBJ>0.0.0.0  0 0</PIN_FLD_SERVICE_OBJ>`<br>
`                <PIN_FLD_BILL_OBJ>0.0.0.1 /bill 157592 0</PIN_FLD_BILL_OBJ>`<br>
`                <PIN_FLD_AR_BILL_OBJ>0.0.0.1 /bill 157592 0</PIN_FLD_AR_BILL_OBJ>`<br>
`                <PIN_FLD_BAL_GRP_OBJ>0.0.0.1 /balance_group 158441 0</PIN_FLD_BAL_GRP_OBJ>`<br>
`                <PIN_FLD_AMOUNT>1587.3</PIN_FLD_AMOUNT>`<br>
`                <PIN_FLD_DISCOUNT>0</PIN_FLD_DISCOUNT>`<br>
`                <PIN_FLD_ACCOUNT_NO>0.0.0.1-159593</PIN_FLD_ACCOUNT_NO>`<br>
`                <PIN_FLD_NAMEINFO elem="1">`<br>
`                        <PIN_FLD_SALUTATION>Mr</PIN_FLD_SALUTATION>`<br>
`                        <PIN_FLD_FIRST_NAME>John</PIN_FLD_FIRST_NAME>`<br>
`                        <PIN_FLD_MIDDLE_NAME>D</PIN_FLD_MIDDLE_NAME>`<br>
`                        <PIN_FLD_LAST_NAME>Doe</PIN_FLD_LAST_NAME>`<br>
`                        <PIN_FLD_COMPANY></PIN_FLD_COMPANY>`<br>
`                </PIN_FLD_NAMEINFO>`<br>
`        </PIN_FLD_RESULTS>`<br>
`        <PIN_FLD_RESULTS elem="1">`<br>
`                <PIN_FLD_POID>0.0.0.1 /item/misc 159640 2</PIN_FLD_POID>`<br>
`                <PIN_FLD_ITEM_NO>B1-3,1</PIN_FLD_ITEM_NO>`<br>
`                <PIN_FLD_NAME>Usage</PIN_FLD_NAME>`<br>
`                <PIN_FLD_ITEM_TOTAL>99</PIN_FLD_ITEM_TOTAL>`<br>
`                <PIN_FLD_DUE>0</PIN_FLD_DUE>`<br>
`                <PIN_FLD_TRANSFERED>0</PIN_FLD_TRANSFERED>`<br>
`                <PIN_FLD_ADJUSTED>0</PIN_FLD_ADJUSTED>`<br>
`                <PIN_FLD_DISPUTED>0</PIN_FLD_DISPUTED>`<br>
`                <PIN_FLD_RECVD>0</PIN_FLD_RECVD>`<br>
`                <PIN_FLD_WRITEOFF>-99</PIN_FLD_WRITEOFF>`<br>
`                <PIN_FLD_EFFECTIVE_T>1675227600</PIN_FLD_EFFECTIVE_T>`<br>
`                <PIN_FLD_ACCOUNT_OBJ>0.0.0.1 /account 159593 8</PIN_FLD_ACCOUNT_OBJ>`<br>
`                <PIN_FLD_BILLINFO_OBJ>0.0.0.1 /billinfo 156905 3</PIN_FLD_BILLINFO_OBJ>`<br>
`                <PIN_FLD_AR_BILLINFO_OBJ>0.0.0.1 /billinfo 156905 3</PIN_FLD_AR_BILLINFO_OBJ>`<br>
`                <PIN_FLD_SERVICE_OBJ>0.0.0.0  0 0</PIN_FLD_SERVICE_OBJ>`<br>
`                <PIN_FLD_BILL_OBJ>0.0.0.1 /bill 158953 0</PIN_FLD_BILL_OBJ>`<br>
`                <PIN_FLD_AR_BILL_OBJ>0.0.0.1 /bill 158953 0</PIN_FLD_AR_BILL_OBJ>`<br>
`                <PIN_FLD_BAL_GRP_OBJ>0.0.0.1 /balance_group 158441 0</PIN_FLD_BAL_GRP_OBJ>`<br>
`                <PIN_FLD_AMOUNT>99</PIN_FLD_AMOUNT>`<br>
`                <PIN_FLD_DISCOUNT>0</PIN_FLD_DISCOUNT>`<br>
`                <PIN_FLD_ACCOUNT_NO>0.0.0.1-159593</PIN_FLD_ACCOUNT_NO>`<br>
`        </PIN_FLD_RESULTS>`<br>
`</PCM_CLIENT>`<br>


## Error Return:

NULL

## Basic Example using string flist:

<pre>
$xml_str = pcm_op(PCM_OP_AR_GET_BILL_ITEMS, "0 PIN_FLD_POID       POID [0] 0.0.0.1 /account 159593 99\n
0 PIN_FLD_AR_BILLINFO_OBJ   POID [0] 0.0.0.1 /billinfo 156905 220\n
0 PIN_FLD_INCLUDE_CHILDREN    INT [0] 1\n
0 PIN_FLD_STATUS ENUM [0] 6\n");
</pre>

## Basic Example using array flist:

<pre>
$data = [
    "PIN_FLD_POID" => "0.0.0.1 /account 159593 0",    
    "PIN_FLD_ARGS" => [
        [
            "PIN_FLD_BILL_OBJ" => "0.0.0.1 /bill 199707 5",
            "PIN_FLD_DUE_T" => 1746158467
        ]
    ]
];

$xml_return = pcm_op( pcm_get_custom_opcode("C_OP_CHANGE_DOM") , $data , 0);
</pre>


## Example for call a custom opcode:


`$xml_str = pcm_op(pcm_get_custom_opcode(CUSTOM_PCM_OPCODE), "0 PIN_FLD_POID       POID [0] 0.0.0.1 /account 159593 99\n");`

## Example for call with optional PCM Flag:

`$xml_str = pcm_op(PCM_OP_READ_OBJ, "0 PIN_FLD_POID       POID [0] 0.0.0.1 /account 159593 99\n", PCM_OPFLG_NO_DESCEND);`

