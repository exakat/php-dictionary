# PHP\_INT\_MAX
``PHP_INT_MAX`` is the largest integer that can be processed by PHP. 

Nowadays, ``PHP_INT_MAX`` is often 9223372036854775807. This value depends on the underlying machine: in particular, 64-bit machine and OS have larger values of ``PHP_INT_MAX``, while 32-bit ones have smaller. The hardware and the software have to be compatible to provide a larger value of ``PHP_INT_MAX``.

Beyond ``PHP_INT_MAX``, integers are often converted to floats, and loose precision. 

There is also ``PHP_INT_MIN``, which is the negative version of ``PHP_INT_MAX``, minus one.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php_int_max.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php_int_max.html","name":"PHP_INT_MAX","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Sun, 30 Aug 2026 15:10:34 +0000","dateModified":"Sun, 30 Aug 2026 15:10:34 +0000","description":"PHP_INT_MAX is the largest integer that can be processed by PHP","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php_int_max.html"]}],"keywords":["native constant"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/integer.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/float.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php_int_min.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/precision.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/absolute-value.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/implementation-defined-behavior.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php_eol.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/signed-integer.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/reserved.constants.php"},{"@type":"CreativeWork","name":"PHP Integers Guide: Types, Limits, and Conversions","url":"https:\/\/flatcoding.com\/tutorials\/php\/php-int\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"php_int_max"}]}]}</script>
```php
<?php

$max = PHP_INT_MAX;

var_dump(is_int($max)); // true

?>
```

**[Documentation](https://www.php.net/manual/en/reserved.constants.php)**
## See Also

+ [PHP Integers Guide: Types, Limits, and Conversions](https://flatcoding.com/tutorials/php/php-int/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [integer](integer.html)
+ [Floating Point Numbers](float.html)
+ [PHP\_INT\_MIN](php_int_min.html)
+ [precision](precision.html)
+ [Absolute Value](absolute-value.html)
+ [Implementation-Defined Behavior](implementation-defined-behavior.html)
+ [PHP\_EOL](php_eol.html)
+ [Signed Integer](signed-integer.html)
