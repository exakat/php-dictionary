# Object Invasion
PHP allows objects of one class to access private structures of an object of the same class.

This is useful when cloning or importing objects with ``__set_state()``: within the same class, those methods can create new objects and assign all their properties.

This feature break OOP encapsulation: even when using private visibility, it is possible to access then from outside the object.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object-invasion.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object-invasion.html","name":"Object Invasion","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"PHP allows objects of one class to access private structures of an object of the same class","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object-invasion.html"]}],"keywords":["oop","visibility","object","feature"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__set_state.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.oop5.visibility.php#language.oop5.visibility-other-objects"},{"@type":"CreativeWork","name":"Accessing private properties from other instances","url":"https:\/\/verraes.net\/2011\/03\/accessing-private-properties-from-other-instances\/"},{"@type":"CreativeWork","name":"Class Invasion Both Ways","url":"https:\/\/php-tips.readthedocs.io\/en\/latest\/tips\/class_invasion_reciproque.html"},{"@type":"CreativeWork","name":"How to easily access private properties and methods in PHP","url":"https:\/\/freek.dev\/3048-how-to-easily-access-private-properties-and-methods-in-php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"object-invasion"}]}]}</script>
```php
<?php

class Elephpant {
    private $trunkLength = 0;

    // accessing a different object
    function trumpet(Elephpant $elephpant) {
        $elephpant->trunkLength = $this->trunkLength;
    }

    function __set_state($array) {
        $object = new self();
        $object->trunkLength = $array['trunkLength'];

        return $object;
    }
}

?>
```

**[Documentation](https://www.php.net/manual/en/language.oop5.visibility.php#language.oop5.visibility-other-objects)**
## See Also

+ [Accessing private properties from other instances](https://verraes.net/2011/03/accessing-private-properties-from-other-instances/)
+ [Class Invasion Both Ways](https://php-tips.readthedocs.io/en/latest/tips/class_invasion_reciproque.html)
+ [How to easily access private properties and methods in PHP](https://freek.dev/3048-how-to-easily-access-private-properties-and-methods-in-php)

## Composer packages

+ [spatie/invade](https://packagist.org/packages/spatie/invade)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [\_\_set\_state() Method](__set_state.html)
+ [Object](object.html)

## Related packages

+ [spatie/invade](https://packagist.org/packages/spatie/invade)
