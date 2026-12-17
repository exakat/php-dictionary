# Implicit
A feature is implicit when it is available, yet not explicitly visible. 

For example, objects are passed by reference to functions: any change applied to that object, inside the function, is also available in the calling context.

Until PHP 8.4, it was possible to assign ``null`` as a default value to any typed parameter: ``null`` was implicitly an accepted type for that value.

The contrary to implicit is explicit. This notion shares similarities with hidden features and collateral features.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/implicit.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/implicit.html","name":"Implicit","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"A feature is implicit when it is available, yet not explicitly visible","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/implicit.html"]}],"keywords":["concept"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/explicit.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/appeasement-pattern.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/distributed-state.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/hidden-state.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/implicit-state.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Implicit_type_conversion"},{"@type":"CreativeWork","name":"Type conversion (Wikipedia)","url":"https:\/\/en.wikipedia.org\/wiki\/Type_conversion"},{"@type":"CreativeWork","name":"Type Juggling","url":"https:\/\/www.php.net\/manual\/en\/language.types.type-juggling.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"implicit"}]}]}</script>
```php
<?php

function trumpet($object) {
    $object->age = 1;
}

$object = new stdClass();
trumpet($object);
echo $object->age;

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Implicit_type_conversion)**
## See Also

+ [Type conversion (Wikipedia)](https://en.wikipedia.org/wiki/Type_conversion)
+ [Type Juggling](https://www.php.net/manual/en/language.types.type-juggling.php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Explicit](explicit.html)
+ [Appeasement Pattern](appeasement-pattern.html)
+ [Distributed State](distributed-state.html)
+ [Hidden State](hidden-state.html)
+ [Implicit State](implicit-state.html)
