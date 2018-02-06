**You dont need to use AES128 you can also AES192 or AES256**


Do you want to encrypt a file, with aes?

Here is a tutorial how to do, with this php class.


We start like this:

We prepare a Aes, and get a file content to encrypt it.
```
<?php
include('Aes.php');
$crypt = new saikonophpAes(null,null, "AES128");
$file_to_encrypt = file_get_contents('folder/file.exe'); //any extension supported also images and zip..
```


We will continue with encryption.
```
<?php
$encrypted = $crypt->encrypt($file_to_encrypt);
```


And then we make a simple file, with encrypted string like this:
```
<?php
file_put_contents('folder/myencryptedfile.exe', $encrypted);
```


Before decryption save encryption key and iv key in a database or file.
```
<?php
$crypt->getEncryptionKey();
$crypt->getIvKey();
```


And decryption part, will look like this:

```
<?php
include('encrypt/Aes.php');
$crypt = new saikonophpAes('my saved encryption key','my saved iv key', "AES128");
$encrypted_file = file_get_contents('folder/myencryptedfile.exe');
$decrypted_file = $crypt->decrypt($encrypted_file);
file_put_contents('folder/file.exe', $decrypted_file);
```




