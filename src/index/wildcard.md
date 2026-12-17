# Wildcard
The wildcard, for example the ``*``, ``%``, ``_``, ``~`` characters, is a placeholder that matches anything.

Wildcards are used in various places:

+ Glob patterns, to match any number of characters: ``*.php`` matches any PHP file
+ Regex patterns, with ``.*`` or ``.*?``
+ ``mixed`` type is a wildcard type
+ ``~`` in autoloading definition, which defines a minimum version

In autoloading, wildcards allow mapping entire namespaces at once.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/wildcard.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/wildcard.html","name":"Wildcard","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"The wildcard, for example the *, %, _, ~ characters, is a placeholder that matches anything","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/wildcard.html"]}],"keywords":["pattern"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/glob.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mixed.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/variadic.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/regex.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tilde.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/star.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.basic-syntax.php"},{"@type":"CreativeWork","name":"PHP: glob()","url":"https:\/\/www.php.net\/manual\/en\/function.glob.php"},{"@type":"CreativeWork","name":"Wildcard character - Wikipedia","url":"https:\/\/en.wikipedia.org\/wiki\/Wildcard_character"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"wildcard"}]}]}</script>
```php
<?php

    // glob patterns with wildcard
    foreach (glob('*.php') as $filename) {
        echo "$filename\n";
    }
    
    // Variadic arguments (spread operator)
    function trumpet(...$args) {
        print_r($args);
    }

    trumpet(1, 2, 3);

    // mixed type (PHP 8.0+)
    function forage(mixed $value): mixed {
        return $value;
    }

?>
```

**[Documentation](https://www.php.net/manual/en/language.basic-syntax.php)**
## See Also

+ [PHP: glob()](https://www.php.net/manual/en/function.glob.php)
+ [Wildcard character - Wikipedia](https://en.wikipedia.org/wiki/Wildcard_character)

## Composer packages

+ [okapi/wildcards](https://packagist.org/packages/okapi/wildcards)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [glob()](glob.html)
+ [Mixed](mixed.html)
+ [Variadic](variadic.html)
+ [Regular Expression](regex.html)
+ [Tilde ~](tilde.html)
+ [Star \*](star.html)

## Related packages

+ [okapi/wildcards](https://packagist.org/packages/okapi/wildcards)
