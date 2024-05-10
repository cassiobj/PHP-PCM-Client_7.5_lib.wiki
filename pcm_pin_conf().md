# pcm_pin_conf
Retrieve a setting from pin.conf file

## Syntax:

pcm_pin_conf(< string program >, < string token >, < type > )

**Types:**
<pre>
STR - retrieve data string
INT - retrieve data integer
DECIMAL - retrieve data in double format
POID - retrieve data into array
</pre>


## Returns:

Return a value in String, Integer, Double or Array Value

Array:
<pre>
(
[db] => <database number>
[type] => <type or class>
[id] => <poid_id>
)
</pre>

## Error Return:

NULL

## Basic Examples:

Code:
<pre>
echo "\n";
echo pcm_pin_conf("sample_act", "logfile", "STR");
echo "\n";
echo pcm_pin_conf("PHP-PCM-Client", "minvalue", "DECIMAL");
echo "\n";
echo pcm_pin_conf("-", "userid", "STR");
echo "\n";
print_r(pcm_pin_conf("-", "userid", "POID"));
echo "\n";
</pre>

Shows:
<pre>
sample_act.pinlog
20.3
0.0.0.1 /service/pcm_client 1
Array
(
    [db] => 1
    [type] => /service/pcm_client
    [id] => 1
)
</pre>