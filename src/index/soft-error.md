# Soft Error
A soft error is a problem that PHP reports but does not stop on. Execution continues after it, so the script may still produce a result, possibly a wrong one. Soft errors are ``E_WARNING``, ``E_NOTICE`` and ``E_DEPRECATED``, and they are shown or logged according to error_reporting and display_errors.

A hard error, such as a fatal error, stops the script on the spot.

A soft error can be turned into a hard one, for example with ``set_error_handler()`` that throws an ``ErrorException``.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-error.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-error.html","name":"Soft Error","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"A soft error is a problem that PHP reports but does not stop on","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-error.html"]}],"alternateName":["non-fatal-error"],"keywords":["errors","soft"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/error.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/fatal-error.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/set_error_handler.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/error_reporting.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/errorfunc.constants.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"soft-error"}]}]}</script>
```php
<?php

    set_error_handler(function (int $severity, string $message, string $file, int $line): bool {
        throw new ErrorException($message, 0, $severity, $file, $line);  // soft error becomes hard
    });

    $x = [] ;
    echo $x['missing'];  // E_WARNING, now an ErrorException

```

**[Documentation](https://www.php.net/manual/en/errorfunc.constants.php)**
## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Error](error.html)
+ [Fatal Error](fatal-error.html)
+ [set\_error\_handler()](set_error_handler.html)
+ [Error Reporting](error_reporting.html)
