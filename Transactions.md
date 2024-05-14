# Transactions
***
This topic explans how to use transactions operations.

## pcm_open_transaction()

This function opens a transaction in CM according with FLAG parameters.<br>

**SYNTAX:**

<pre>
pcm_open_transaction( < pcm op trans flag> , [optional flist])
</pre>

FLAGS: PCM_TRANS_OPEN_READONLY, PCM_TRANS_OPEN_READWRITE, PCM_TRANS_OPEN_GLOBALTRANSACTION, PCM_TRANS_OPEN_LOCK_OBJ, PCM_TRANS_OPEN_LOCK_DEFAULT

**Returns**

0 = Sucess<br>
-1 = Error

**Example:**
<pre>
pcm_open_transaction(PCM_TRANS_OPEN_READWRITE);
</pre>

## pcm_abort_transaction()

This funtion close a transaction previously opened with pcm_open_transaction and will rollback all changes made during opened session.<br>

**SYNTAX:**

<pre>
pcm_abort_transaction()
</pre>

**Returns**

0 = Sucess<br>
-1 = Error

**Example:**
<pre>
pcm_abort_transaction();
</pre>

## pcm_commit_transaction()

This funtion close a transaction previously opened with pcm_open_transaction and will commit all changes made during opened session.<br>

**SYNTAX:**

<pre>
pcm_commit_transaction()
</pre>

**Returns**

0 = Sucess<br>
-1 = Error

**Example:**
<pre>
pcm_commit_transaction();
</pre>

