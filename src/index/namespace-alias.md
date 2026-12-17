# Namespace Alias
PHP can alias, or import, constants, functions, classes, interfaces, traits, enumerations and namespaces. 

This makes the code shorter, as the imported structure can be called with its alias name, instead of the fully qualified name. 

Aliasing solves naming conflicts, by giving another local name to any structure.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/namespace-alias.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/namespace-alias.html","name":"Namespace Alias","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Sat, 22 Aug 2026 08:06:24 +0000","dateModified":"Sat, 22 Aug 2026 08:06:24 +0000","description":"PHP can alias, or import, constants, functions, classes, interfaces, traits, enumerations and namespaces","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/namespace-alias.html"]}],"keywords":["alias","naming conflict"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/use-alias.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.namespaces.importing.php"},{"@type":"CreativeWork","name":"How to Use PHP Namespaces, Part 2: Importing, Aliases, and Name Resolution","url":"https:\/\/www.sitepoint.com\/php-namespaces-import-alias-resolution\/"},{"@type":"CreativeWork","name":"PHP Aliasing\/Importing namespaces","url":"https:\/\/www.tutorialspoint.com\/php-aliasing-importing-namespaces"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"namespace-alias"}]}]}</script>
```php
<?php

namespace a {
    class x {
    }
}

namespace b {
    use a\x as aX;
}

?>
```

**[Documentation](https://www.php.net/manual/en/language.namespaces.importing.php)**
## See Also

+ [How to Use PHP Namespaces, Part 2: Importing, Aliases, and Name Resolution](https://www.sitepoint.com/php-namespaces-import-alias-resolution/)
+ [PHP Aliasing/Importing namespaces](https://www.tutorialspoint.com/php-aliasing-importing-namespaces)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Use Alias](use-alias.html)
