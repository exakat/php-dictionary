# Stubs Files
Stubs files are PHP code, that contains only the definitions of classic PHP structures. Functions, constants, classes, interfaces, are defined, without any actual code in their body. They provide the definitions and signatures, in particular for type analysis or static code analysis reviews.

Stubs files are also used for PHP code templates: they are mostly made of PHP code, with placeholders, for later generations.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/stubs.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/stubs.html","name":"Stubs Files","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Mon, 31 Aug 2026 17:35:28 +0000","dateModified":"Mon, 31 Aug 2026 17:35:28 +0000","description":"Stubs files are PHP code, that contains only the definitions of classic PHP structures","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/stubs.html"]}],"keywords":["concept"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compact.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/function.extract.php"},{"@type":"CreativeWork","name":"Stub Files - PHPStan User Guide","url":"https:\/\/phpstan.org\/user-guide\/stub-files"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"stubs"}]}]}</script>
```php
<?php

    $a = 0; // $a is getting overwritten
    $array = extract(['a' => 1, 'b' => 2]);

    echo $a + $b; // 2

?>
```

**[Documentation](https://www.php.net/manual/en/function.extract.php)**
## See Also

+ [Stub Files - PHPStan User Guide](https://phpstan.org/user-guide/stub-files)

## Composer packages

+ [php-stubs/generator](https://packagist.org/packages/php-stubs/generator)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [compact()](compact.html)

## Related packages

+ [php-stubs/generator](https://packagist.org/packages/php-stubs/generator)
