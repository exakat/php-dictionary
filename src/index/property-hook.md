# Property Hook
Property hooks are a feature of PHP 8.4, where accessors can be defined with the property. 

Hooks are for ``set`` and ``get``: they allow extra commands to be always executed at setting or getting time of a property. 

Hooks look like the magic methods ``__set`` and ``__get``, with a few differences: they are dedicated to a property, and easier to write.

Property hooks are also called ``Property Accessors``, in other languages.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/property-hook.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/property-hook.html","name":"Property Hook","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Property hooks are a feature of PHP 8","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/property-hook.html"]}],"keywords":["class","method","rfc","feature"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/property.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__get.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__set.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-method.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/double-arrow.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-constant.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/virtual-property.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/writeable.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/getter.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-declaration-property.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.oop5.property-hooks.php"},{"@type":"CreativeWork","name":"PHP 8.4 Property Hooks","url":"https:\/\/ashallendesign.co.uk\/blog\/php-84-property-hooks"},{"@type":"CreativeWork","name":"PHP 8.4 Property Hooks: The Ultimate Guide for Developers","url":"https:\/\/qirolab.com\/posts\/php-84-property-hooks"},{"@type":"CreativeWork","name":"PHP RFC: Property hook improvements","url":"https:\/\/wiki.php.net\/rfc\/hook_improvements"},{"@type":"CreativeWork","name":"A Guide to PHP 8.4 Property Hooks","url":"https:\/\/www.zend.com\/blog\/php-8-4-property-hooks"},{"@type":"CreativeWork","name":"PHP\u2019s New Property Hooks Are Here\u2014But Should You Use Them?","url":"https:\/\/hackernoon.com\/phps-new-property-hooks-are-herebut-should-you-use-them"},{"@type":"CreativeWork","name":"Using property hooks in PHP","url":"https:\/\/dyrynda.com.au\/blog\/using-property-hooks-in-php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"property-hook"}]}]}</script>
```php
<?php

    class Elephpant {
        public string $trunkLength {
            // this is the single line definition of a hook
            // the expression is the returned value
            get => $this->trunkLength . '1';

            set {
                // $value is the unique parameter of that function
                $this->trunkLength = $value;
            }
        }
    }

?>
```

**[Documentation](https://www.php.net/manual/en/language.oop5.property-hooks.php)**
## See Also

+ [PHP 8.4 Property Hooks](https://ashallendesign.co.uk/blog/php-84-property-hooks)
+ [PHP 8.4 Property Hooks: The Ultimate Guide for Developers](https://qirolab.com/posts/php-84-property-hooks)
+ [PHP RFC: Property hook improvements](https://wiki.php.net/rfc/hook_improvements)
+ [A Guide to PHP 8.4 Property Hooks](https://www.zend.com/blog/php-8-4-property-hooks)
+ [PHP’s New Property Hooks Are Here—But Should You Use Them?](https://hackernoon.com/phps-new-property-hooks-are-herebut-should-you-use-them)
+ [Using property hooks in PHP](https://dyrynda.com.au/blog/using-property-hooks-in-php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Properties](property.html)
+ [\_\_get() Method](__get.html)
+ [\_\_set() Method](__set.html)
+ [Magic Methods](magic-method.html)
+ [Double Arrow](double-arrow.html)
+ [Magic Constants](magic-constant.html)
+ [Virtual Property](virtual-property.html)
+ [Writeable](writeable.html)
+ [Class Getter Method](getter.html)
+ [Property Type Declaration](type-declaration-property.html)
