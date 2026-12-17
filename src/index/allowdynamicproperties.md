# Allow Dynamic Properties
This is a native PHP attribute, which tells the engine that a class can dynamically create properties without declaring them.

This attribute may be added to any class. It is not necessary with ``stdClass``.

The attributes allow any dynamic property: there is no way to restrict this to a set of names or a number without other means.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/allowdynamicproperties.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/allowdynamicproperties.html","name":"Allow Dynamic Properties","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"This is a native PHP attribute, which tells the engine that a class can dynamically create properties without declaring them","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/allowdynamicproperties.html"]}],"keywords":["attribute","php attribute","native attribute"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php-native-attribute.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php-attribute.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.attributes.classes.php"},{"@type":"CreativeWork","name":"No More Dynamic Properties in PHP 9.","url":"https:\/\/medium.com\/@dotcom.software\/no-more-dynamic-properties-in-php-9-the-language-is-evolving-260fd70da5e8"},{"@type":"CreativeWork","name":"I hate the deprecation of dynamic properties.","url":"https:\/\/www.reddit.com\/r\/PHP\/comments\/10u90o2\/i_hate_the_deprecation_of_dynamic_properties\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"allowdynamicproperties"}]}]}</script>
```php
<?php

class Elephpant {
    function trumpet() {
        // creation of a property, without prior definition
        // This yields an error
        $this->trunkLength  = 1;
    }
}

#[AllowDynamicProperty]
class Herd {
    function trumpet() {
        // creation of a property, without prior definition
        // This doesn't yields an error
        $this->trunkLength  = 1;
    }
}

class Waterhole extends Stdclass {
    function trumpet() {
        // creation of a property, without prior definition
        // This doesn't yields an error, yet no attribute
        $this->trunkLength  = 1;
    }
}

?>
```

**[Documentation](https://www.php.net/manual/en/language.attributes.classes.php)**
## See Also

+ [No More Dynamic Properties in PHP 9.](https://medium.com/@dotcom.software/no-more-dynamic-properties-in-php-9-the-language-is-evolving-260fd70da5e8)
+ [I hate the deprecation of dynamic properties.](https://www.reddit.com/r/PHP/comments/10u90o2/i_hate_the_deprecation_of_dynamic_properties/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [PHP Native Attribute](php-native-attribute.html)
+ [PHP Native Attributes](php-attribute.html)
