Welcome to the AES_PHP wiki!

First, we explain which functions this class have.

```
<?php
include('Aes.php');
```
Then

```
<?php
//avalible: AES128 AES192 AES256 or aes128 aes192 aes256.
//new saikonophpAes($encryption_key,$iv,'aes128');
$encryption = new saikonophpAes(null,null,'aes128');
```
**You dont need to use AES128 you can also AES192 or AES256**


If you specify encryption key and iv as null, they will be created, depends on encryption type.


You can specify your own keys.
```
<?php
$crypt = saikonophpAes('asfasfas','sagfasfgasfasf','aes128');
```

Then we need to encrypt file, or string.
```
<?php
$string_to_encrypt = 'abcd';
$encrypted = $crypt->encrypt($string_to_encrypt);
```


But that is not all. We need to save iv and encryption key for later decryption.
```
<?php
$encryptionkey = $crypt->getEncryptionKey();
$iv = $crypt->getIvKey();
```

This two need to be safe in database or file.


If we want to decrypt the string, do it like this:
```
<?php

$crypt = new saikonophpAes('encryption key from step before','iv key from step before','aes128');
$crypt->decrypt($encrypted)

```

You can just select encryption key and iv key like this:
```
<?php
$crypt->setEncryptionKey('encryption key');
$crypt->setIvKey('iv key');
```

If you want to change encryption type, do it like this.
```
<?php
$crypt->setEncryptionType('aes192');
```

But, after changing encryption type, we need to generate a new encryption key and iv key, for better security.
We can do it like this:
We will use new functions generateNewEncryptionKey,generateNewIvKey and getEncryptionType.
```
<?php
$crypt->setEncryptionKey($crypt->generateNewEncryptionKey($crypt->getEncryptionType()));
$crypt->setIvKey($crypt->generateNewIvKey($crypt->getEncryptionType()));
```

Or you can just select a random encryption type.

```
<?php
//$crypt->selectRandomEncryptionType();
//this also return which encryption type is selected, so we can use it like this
echo $crypt->selectRandomEncryptionType();
```

And then again make a new keys.

```
<?php
$crypt->setEncryptionKey($crypt->generateNewEncryptionKey($crypt->getEncryptionType()));
$crypt->setIvKey($crypt->generateNewIvKey($crypt->getEncryptionType()));
```
```