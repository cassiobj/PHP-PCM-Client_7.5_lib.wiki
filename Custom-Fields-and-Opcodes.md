# Handling Custom Fields and Opcodes
***

Just like in Oracle BRM custom processes in C/C++, to use custom fields and opcodes, you will convert the custom_flds.h and custom_ops.h custom files in the same way and set the data in the pin.conf file.

**IMPORTANT**<br>
Number of opcode or field must be less or equal than 9999999(7 digits).<br>
Max size for field or opcode name is 60 characters.

## parse_phppcm_custom_ops_fdls.pl

This script will convert include header fiels for custom fields and opcodes into a csv table to be loaded in memory later.<br>
**SYNTAX:**
<pre>
parse_phppcm_custom_ops_fdls.pl -I <input file> -O <output file>
        -h      help
        -I      input file
        -O      output file
</pre>

You can concatenate custom_flds.h and custom_flds.h into one single file to convert.<br>
**Example:**
<pre>
cat custom_flds.h custom_ops.h > prov.h
parse_phppcm_custom_ops_fdls.pl -I prov.h -O custom_flds_ops.csv
</pre>

## Setting custom fields and opcodes table file into pin.conf

Open pin.conf file used by php (see https://github.com/cassiobj/PHP-PCM-Client_7.5_lib/wiki/Setting-pin.conf-and-logfile), and set the follow information.<br>
`- PHP-PCM-Client php_ops_fields_extension_file <dir/filename>`

**Example**
<pre>
- PHP-PCM-Client php_ops_fields_extension_file /etc/custom_flds_ops.csv
</pre>