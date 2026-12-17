# PAM
The acronym ``PAM`` has several meanings in the PHP ecosystem.

+ PAM, Pluggable Authentication Module: a mechanism on Unix-like systems that lets applications authenticate users through interchangeable modules, without hard-coding the authentication method. A PHP extension, such as ``php-pam``, exposes PAM to PHP scripts so that a web application can check credentials against the operating system's accounts.
+ phpIPAM: an open-source IP address management (IPAM) web application written in PHP. It tracks IP addresses, subnets, VLANs and devices. It is an application, not a PHP library.
+ pamPHP: a PHP runtime that keeps the application in memory between requests, instead of reloading it on every request, in the spirit of "PHP always in memory".
+ PAM native: the native edition of pamPHP, documented separately from the main pamPHP documentation.

When reading PHP code or documentation, check the context to know which meaning is intended.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pam.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pam.html","name":"PAM","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"The acronym PAM has several meanings in the PHP ecosystem","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pam.html"]}],"alternateName":["pluggable-authentication-module","php-pam","phpipam","pamphp"],"keywords":["concept","authentication","disambiguation"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/authentication.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Pluggable_authentication_module"},{"@type":"CreativeWork","name":"phpIPAM","url":"https:\/\/phpipam.net\/"},{"@type":"CreativeWork","name":"pamPHP: PHP always in memory","url":"https:\/\/pamphp.com\/"},{"@type":"CreativeWork","name":"PHP PAM extension (amishmm\/php-pam)","url":"https:\/\/github.com\/amishmm\/php-pam"},{"@type":"CreativeWork","name":"PAM native documentation","url":"https:\/\/push-in.github.io\/pam-docs\/native\/overview\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"pam"}]}]}</script>
```php
<?php

    // Pluggable Authentication Module: authenticate a user against the system accounts
    // (the function is provided by a PAM extension, not by PHP core)
    $user = $_POST['user'];
    $password = $_POST['password'];

    // IP address management: a subnet is tracked in phpIPAM, not in PHP code
    $ip = ip2long('192.168.1.10');

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Pluggable_authentication_module)**
## See Also

+ [phpIPAM](https://phpipam.net/)
+ [pamPHP: PHP always in memory](https://pamphp.com/)
+ [PHP PAM extension (amishmm/php-pam)](https://github.com/amishmm/php-pam)
+ [PAM native documentation](https://push-in.github.io/pam-docs/native/overview/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Authentication](authentication.html)
