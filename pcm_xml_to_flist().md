# pcm_xml_to_flist
Function to convert xml string format into flist in string format.

**IMPORTANT**
This function makes searchs for fields specs in /dd/fields to retrieve field information to create flist.Therefore, depending on the size of the flist, this may require more processing

## Syntax:

pcm_xml_to_flist(<flist in XML format>)

## Returns:

Flist in string Ex:

`0  PIN_FLD_POID      POID [0] 0.0.0.1 /bill 276565 0`<br>
`0  PIN_FLD_NAMEINFO      ARRAY [1]`<br>
`1    PIN_FLD_ADDRESS      STR [0] "Test Street, 100"`<br>
`1    PIN_FLD_CANON_COMPANY      STR [0] "Company teste"`<br>
`0  PIN_FLD_NAMEINFO      ARRAY [2]`<br>
`1    PIN_FLD_ADDRESS      STR [0] "Test Street2, 100"`<br>
`1    PIN_FLD_CANON_COMPANY      STR [0] "Company teste2"`<br>

## Error Return:

NULL

## Basic Example:

`$xml = "<PCM_CLIENT><PIN_FLD_POID>0.0.0.1 /bill 276565</PIN_FLD_POID>\`<br>
`<PIN_FLD_NAMEINFO elem=\"1\">\`<br>
`<PIN_FLD_ADDRESS>Test Street, 100</PIN_FLD_ADDRESS>\`<br>
`<PIN_FLD_CANON_COMPANY>Company teste</PIN_FLD_CANON_COMPANY>\`<br>
`</PIN_FLD_NAMEINFO>\`<br>
`<PIN_FLD_NAMEINFO elem=\"2\">\`<br>
`<PIN_FLD_ADDRESS>Test Street2, 100</PIN_FLD_ADDRESS>\`<br>
`<PIN_FLD_CANON_COMPANY>Company teste2</PIN_FLD_CANON_COMPANY>\`<br>
`</PIN_FLD_NAMEINFO>\`<br>
`</PCM_CLIENT>";`<br>

`echo  pcm_xml_to_flist($xml);`



