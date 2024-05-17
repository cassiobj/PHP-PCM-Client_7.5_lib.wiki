# How to connect multiple Connection Manager Instances
***

There is a way to connect multiple CM instances using PHP-PCM-Client. 
Originaly, any php function, that requires run under CM conection, will connect with CM automaticaly, without specific code to call any connect function.

To solve multiple CMs connections problem without expose context informations about connections for php users, all the connections are automaticaly managed by an array of connections, which programer just switch pointer of array to set new CMs connection.
Then, the programmer can set a pointer context to make a CM conection and proceed pcm operations; change the context pointer to another CMs connection to proceed other operations in other CM instance, and back to first pointer to finish last pcm operations.

To create new CM connections or to switch them, use [pcm_set_context()](https://github.com/cassiobj/PHP-PCM-Client_7.5_lib/wiki/pcm_set_context()) function




