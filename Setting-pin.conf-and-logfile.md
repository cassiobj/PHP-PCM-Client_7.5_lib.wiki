1. Make a copy or create a symbolic link of the pin.conf file from the $PIN_HOME/sys/test directory to the /etc directory, or in the previously configured PHP configuration directory.

2. Open pin.conf and set logfile and loglevel parameters:

`- PHP-PCM-Client logfile ${PIN_HOME}/sys/test/pcm_client.pinlog`

`- PHP-PCM-Client loglevel 3`

Where <br>
0 = no logging<br>
1 = (Default) log error messages only<br>
2 = log error messages and warnings<br>
3 = log error, warning, and debugging messages<br>

