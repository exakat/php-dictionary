# NTS (Non-Thread-Safe)
``NTS``, for Non-Thread-Safe, is a build of PHP compiled without the thread-safety layer. It assumes that one request runs in one process or one thread at a time, so it keeps its interpreter state in plain global variables. It is the usual build for the CLI, for PHP-FPM and for prefork Apache.

Key points:

+ The default build when ``--enable-zts`` is not given; reported as ``PHP_ZTS`` = 0 in the ``PHP_ZTS`` constant.
+ Slightly faster and lighter than a ``ZTS`` build, since it has no thread-safety layer.
+ Extensions must be built for ``NTS`` to load into an ``NTS`` PHP.
+ An extension compiled for ``NTS`` cannot be loaded into a ZTS build, and the reverse also applies.

The opposite build is ``ZTS``, Zend Thread Safety, used by threaded servers such as Apache worker and event MPMs, or FrankenPHP.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nts.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nts.html","name":"NTS (Non-Thread-Safe)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 16:43:59 +0000","dateModified":"Thu, 17 Dec 2026 16:43:59 +0000","description":"NTS, for Non-Thread-Safe, is a build of PHP compiled without the thread-safety layer","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nts.html"]}],"alternateName":["non-thread-safe"],"keywords":["architecture","build","acronym"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/zts.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/thread.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/abi.html"}],"citation":[{"@type":"CreativeWork","name":"What is thread safe or non-thread safe in PHP ?","url":"https:\/\/www.geeksforgeeks.org\/php\/what-is-thread-safe-or-non-thread-safe-in-php\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"nts"}]}]}</script>
```php
<?php

    // Check at runtime which build is running.
    var_dump(PHP_ZTS);  // int(0) on an NTS build, int(1) on a ZTS build

```

## See Also

+ [What is thread safe or non-thread safe in PHP ?](https://www.geeksforgeeks.org/php/what-is-thread-safe-or-non-thread-safe-in-php/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [ZTS (Zend Thread Safety)](zts.html)
+ [Thread](thread.html)
+ [ABI (Application Binary Interface)](abi.html)
