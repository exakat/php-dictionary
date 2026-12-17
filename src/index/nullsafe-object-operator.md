# Null Safe Object Operator
The Null Safe Object Operator behaves like the object operator, until the object is null. Then, instead of failing with a fatal error, it returns null.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nullsafe-object-operator.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nullsafe-object-operator.html","name":"Null Safe Object Operator","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Sep 2026 07:41:41 +0000","dateModified":"Thu, 17 Sep 2026 07:41:41 +0000","description":"The Null Safe Object Operator behaves like the object operator, until the object is null","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nullsafe-object-operator.html"]}],"keywords":["operator","feature","error suppression"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/property.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/method.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object-operator.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/scope-resolution-operator.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.oop5.basic.php#language.oop5.basic.nullsafe"},{"@type":"CreativeWork","name":"This nullsafe operator could come in PHP 8","url":"https:\/\/www.amitmerchant.com\/nullsafe-operator-php\/"},{"@type":"CreativeWork","name":"Mastering Null Safety in PHP 8: A Comprehensive Guide to Using the Null Safe Operator","url":"https:\/\/medium.com\/@prevailexcellent\/mastering-null-safety-in-php-8-a-comprehensive-guide-to-using-the-null-safe-operator-47835ba1140b\/"},{"@type":"CreativeWork","name":"Null safe operator in practice","url":"https:\/\/www.exakat.io\/en\/null-safe-operator-in-practice\/"},{"@type":"CreativeWork","name":"Exploring the Null Safe Operator in PHP","url":"https:\/\/techvblogs.com\/blog\/exploring-the-null-safe-operator-php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"nullsafe-object-operator"}]}]}</script>
```php
<?php

    function trumpet() : ?Elephpant {}
    
    class Elephpant {
        public $trunkLength = 1;
    }
    
    // This will not fail, but also display nothing
    echo trumpet()?->trunkLength;
    
    // This will fail, when trumpet() returns null
    echo trumpet()->trunkLength;

?>
```

**[Documentation](https://www.php.net/manual/en/language.oop5.basic.php#language.oop5.basic.nullsafe)**
## See Also

+ [This nullsafe operator could come in PHP 8](https://www.amitmerchant.com/nullsafe-operator-php/)
+ [Mastering Null Safety in PHP 8: A Comprehensive Guide to Using the Null Safe Operator](https://medium.com/@prevailexcellent/mastering-null-safety-in-php-8-a-comprehensive-guide-to-using-the-null-safe-operator-47835ba1140b/)
+ [Null safe operator in practice](https://www.exakat.io/en/null-safe-operator-in-practice/)
+ [Exploring the Null Safe Operator in PHP](https://techvblogs.com/blog/exploring-the-null-safe-operator-php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Properties](property.html)
+ [Method](method.html)
+ [Object](object.html)
+ [Object Operator ->](object-operator.html)
+ [Scope Resolution Operator ::](scope-resolution-operator.html)
