# How to convert binary BRM Fields

***

Follow single code to convert binary information returned by binary fields returned by opcodes:

<pre>
$xml_str = pcm_op(PCM_OP_READ_OBJ, "0 PIN_FLD_POID       POID [0] 0.0.0.1 /invoice 226060 0", 0);

$doc = new DOMDocument();
$doc->loadXML($xml_str);

// getting Invoice buffer
$pinFldBuffer = trim($doc->getElementsByTagName('PIN_FLD_BUFFER')->item(0)->nodeValue);

// remove blank spaces
$pinFldBuffer = preg_replace('/\s+/', '', $pinFldBuffer);
// convert binary information into string
$invoiceDetail = pack('H*', $pinFldBuffer);
</pre>