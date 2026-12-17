# ZTS (Zend Thread Safety)
``ZTS``, for Zend Thread Safety, is a build of PHP compiled with the thread-safety layer, TSRM, Thread Safe Resource Manager. Each thread gets its own copy of the global interpreter state, so several threads can run PHP code inside one process. The ZTS build is needed by threaded servers and runtimes such as Apache worker and event MPMs, or FrankenPHP.

Key points:

+ Built with --enable-zts; the build is reported by PHP_ZTS in ``phpinfo()`` and by the constant ``PHP_ZTS``.
+ Extensions must be built for ``ZTS`` to load into a ``ZTS`` PHP, and their global state has to be handled per thread.
+ A ``ZTS`` build is slightly slower and uses more memory than an NTS build, because of the thread-safety layer.
+ An extension compiled for ``ZTS`` cannot be loaded into an NTS build, and the reverse also applies.

The opposite build is ``NTS``, non-thread-safe, used by the CLI, PHP-FPM and prefork Apache.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/zts.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/zts.html","name":"ZTS (Zend Thread Safety)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 16:51:37 +0000","dateModified":"Thu, 17 Dec 2026 16:51:37 +0000","description":"ZTS, for Zend Thread Safety, is a build of PHP compiled with the thread-safety layer, TSRM, Thread Safe Resource Manager","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/zts.html"]}],"alternateName":["thread-safe","zend-thread-safety"],"keywords":["architecture","build","acronym"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nts.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/thread.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/multithreading.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/abi.html"}],"citation":[{"@type":"CreativeWork","name":"What is thread safe or non-thread safe in PHP ?","url":"https:\/\/www.geeksforgeeks.org\/php\/what-is-thread-safe-or-non-thread-safe-in-php\/"},{"@type":"CreativeWork","name":"ZTS is the future of PHP","url":"https:\/\/tideways.com\/profiler\/blog\/zts-is-the-future-of-php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"zts"}]}]}</script>
```php
<?php

    // Check at runtime which build is running.
    var_dump(PHP_ZTS);  // int(1) on a ZTS build, int(0) on an NTS build

?>
```

## See Also

+ [What is thread safe or non-thread safe in PHP ?](https://www.geeksforgeeks.org/php/what-is-thread-safe-or-non-thread-safe-in-php/)
+ [ZTS is the future of PHP](https://tideways.com/profiler/blog/zts-is-the-future-of-php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [NTS (Non-Thread-Safe)](nts.html)
+ [Thread](thread.html)
+ [Multithreading](multithreading.html)
+ [ABI (Application Binary Interface)](abi.html)
