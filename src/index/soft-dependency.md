# Soft Dependency
A soft dependency is a package that a project can use but does not need to run. In composer.json it is listed under suggest rather than require, so Composer does not install it by default. The code that uses it must check for the package at runtime, for example with class_exists(), function_exists() or extension_loaded(), and behave sensibly when it is missing.

A hard dependency is listed under require, and Composer always installs it.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-dependency.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-dependency.html","name":"Soft Dependency","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"A soft dependency is a package that a project can use but does not need to run","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-dependency.html"]}],"alternateName":["optional-dependency","suggested-package"],"keywords":["architecture","composer"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/composer.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dependency.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/getcomposer.org\/doc\/04-schema.md#suggest"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"soft-dependency"}]}]}</script>
```php
<?php

    // composer.json: "suggest": { "ext-redis": "Enables the Redis cache backend" }

    if (extension_loaded('redis')) {
        $cache = new RedisCache();
    } else {
        $cache = new FileCache();  // fallback when the soft dependency is absent
    }

```

**[Documentation](https://getcomposer.org/doc/04-schema.md#suggest)**
## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Composer](composer.html)
+ [Dependency](dependency.html)
