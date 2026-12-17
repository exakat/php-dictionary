# mcrypt Extension
``mcrypt`` is a PHP extension that provides access to the ``mcrypt`` library. It provides a variety of cryptographic algorithms. 

``mcrypt`` was deprecated in version 7.1 and removed in version 7.2. It is recommended to use ``sodium`` or ``openssl`` instead.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mcrypt.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mcrypt.html","name":"mcrypt Extension","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"mcrypt is a PHP extension that provides access to the mcrypt library","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mcrypt.html"]}],"keywords":["cryptography"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/libsodium.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/openssl.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/ref.mcrypt.php"},{"@type":"CreativeWork","name":"ext\/sodium","url":"https:\/\/www.php.net\/manual\/en\/book.sodium.php"},{"@type":"CreativeWork","name":"ext\/openssl","url":"https:\/\/www.php.net\/manual\/en\/book.openssl.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"mcrypt"}]}]}</script>
```php
<?php

    $key = pack('H*', "bcb04b7e103a0cd8b54763051cef08bc55abe029fdebae5e1d417e2ffb2a00a3");

    $key_size =  strlen($key);
    echo "Key size: " . $key_size . "\n";
    
    $plaintext = "This string was AES-256 / CBC / ZeroBytePadding encrypted.";

    # create a random IV to use with CBC encoding
    $iv_size = mcrypt_get_iv_size(MCRYPT_RIJNDAEL_128, MCRYPT_MODE_CBC);
    $iv = mcrypt_create_iv($iv_size, MCRYPT_RAND);

    $ciphertext = mcrypt_encrypt(MCRYPT_RIJNDAEL_128, $key,
                                 $plaintext, MCRYPT_MODE_CBC, $iv);

?>
```

**[Documentation](https://www.php.net/manual/en/ref.mcrypt.php)**
## See Also

+ [ext/sodium](https://www.php.net/manual/en/book.sodium.php)
+ [ext/openssl](https://www.php.net/manual/en/book.openssl.php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [libsodium](libsodium.html)
+ [OpenSSL](openssl.html)
