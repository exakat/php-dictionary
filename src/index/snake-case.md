# Snake Case
Snake case, also written ``snake_case`` is a way of writing names without spaces, where:

+ All the letters are set to lower case
+ Each word is separated from the other by an underscore

The underscore letters create ``humps`` like a camel's back: this is the origin of the name.

Snake case is often used for PHP native functions. 

<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/snake-case.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/snake-case.html","name":"Snake Case","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 09 Jul 2026 09:09:32 +0000","dateModified":"Thu, 09 Jul 2026 09:09:32 +0000","description":"Snake case, also written snake_case is a way of writing names without spaces, where:","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/snake-case.html"]}],"keywords":["convention","animal"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pascal-case.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/camel-case.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/constant-case.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/underscore.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/stringcase.org\/cases\/snake\/"},{"@type":"CreativeWork","name":"stringcase website","url":"https:\/\/stringcase.org\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"snake-case"}]}]}</script>
```php
<?php

    function to_lower(string $string): int {
        // PHP native function
        return mb_strtolower($string);
    }

?>
```

**[Documentation](https://stringcase.org/cases/snake/)**
## See Also

+ [stringcase website](https://stringcase.org/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Pascal Case](pascal-case.html)
+ [Camel Case](camel-case.html)
+ [Constant Case](constant-case.html)
+ [Underscore](underscore.html)
