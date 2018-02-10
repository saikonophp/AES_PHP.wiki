**You dont need to use AES128 you can also AES192 or AES256**
# This is for new AES_PHP >= 2.5
In new AES_PHP, it is very simple to encrypt and decrypt a file.
First, we prepare AES_PHP.
```
<?php
include('encrypt/Aes.php');
$crypt = new saikonophpAes(null,null,'aes128');
```
Then we use a function $crypt->encrypt_file($filetoEncrypt, $savetoFile)

$filetoEncrypt is a file, to be encrypted.

$savetoFile is a file (this file will be created), where will be encrypted file stored.
```
<?php
$crypt->encrypt_file('testimage.png', 'tesfile_encrypted.png');
```

Then, we save a encryption key and iv key. In to a database or file.
```
<?php
$crypt->getEncryptionKey();
$crypt->getIvKey();
```
Then, we go to decryption part. We prepare AES_PHP, and we use saved encryption and iv key.
```
<?php
include('encrypt/Aes.php');
$crypt = new saikonophpAes('saved encryption key','saved iv key','aes128');
```
Then we use a function $crypt->decrypt_file($filetodecrypt, $savetoFile)

$filetoEncrypt is a file, to be decrypted..

$savetoFile is a file (this file will be created), where will be decrypted file stored.
```
<?php
$crypt->decrypt_file('testfile_encrypted.png', 'myoriginalfile.png');
```
//myoriginalfile.png is our decrypted file.








# This is for old AES_PHP < 2.5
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




