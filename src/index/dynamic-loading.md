# Dynamic Loading
Dynamic Loading is related to the loading of PHP extensions, at execution time. 

Most of the time, the extensions are compiled with PHP, and loaded at startup. For development purposes, or for distribution purposes, some libraries may be loaded at execution time, with the ``dl()`` function.

``dl()`` calls are considered bad for performances and for security.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dynamic-loading.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dynamic-loading.html","name":"Dynamic Loading","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Fri, 11 Sep 2026 08:43:30 +0000","dateModified":"Fri, 11 Sep 2026 08:43:30 +0000","description":"Dynamic Loading is related to the loading of PHP extensions, at execution time","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dynamic-loading.html"]}],"keywords":["dynamic","feature"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dynamic.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/extension.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/ffi.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/engine.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/library.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/native.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/performance.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/security.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/function.dl.php"},{"@type":"CreativeWork","name":"How to Handle Unloaded PHP Extensions at Runtime","url":"https:\/\/www.sitepoint.com\/php-extension-not-loaded\/"},{"@type":"CreativeWork","name":"Dynamic loading | PHP-CPP","url":"https:\/\/www.php-cpp.com\/documentation\/dynamic-loading"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"dynamic-loading"}]}]}</script>
```php
<?php

    // add extra features to PHP
    dl('ldap.so');

?>
```

**[Documentation](https://www.php.net/manual/en/function.dl.php)**
## See Also

+ [How to Handle Unloaded PHP Extensions at Runtime](https://www.sitepoint.com/php-extension-not-loaded/)
+ [Dynamic loading | PHP-CPP](https://www.php-cpp.com/documentation/dynamic-loading)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Dynamic](dynamic.html)
+ [Extensions](extension.html)
+ [Foreign Function Interface (FFI)](ffi.html)
+ [PHP Engine](engine.html)
+ [Library](library.html)
+ [Native](native.html)
+ [Performance](performance.html)
+ [Security](security.html)
