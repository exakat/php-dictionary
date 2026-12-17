# \_\_set\_state() Method
``__set_state()`` is called when an object has been exported with ``var_export()``, and has to be instantiated again. 

``__set_state()`` is tasked with recreating the object, assigning the previous values to it, and recreating any missing properties, such as database connections or resources.

The ``__set_state()`` method has no counterpart: ``var_export()`` does not use any magic method.

``__set_state()`` is a static method, unlike the other magic methods. ``__set_state()`` is a magic method.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__set_state.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__set_state.html","name":"__set_state() Method","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:35 +0000","dateModified":"Thu, 17 Dec 2026 11:11:35 +0000","description":"__set_state() is called when an object has been exported with var_export(), and has to be instantiated again","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__set_state.html"]}],"keywords":["magic method"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-method.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object-invasion.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.oop5.magic.php#object.set-state"},{"@type":"CreativeWork","name":"PHP's mystical __set_state method","url":"https:\/\/blog.thoughtlabs.com\/blog\/phps-mystical-__set_state-method"},{"@type":"CreativeWork","name":"The __set_state Method","url":"https:\/\/code.mu\/en\/php\/manual\/oop\/method\/set_state\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"__set_state"}]}]}</script>
```php
<?php

    class Elephpant {
        private $values = ['a' => 1,
                           'b' => 2,
                           ];
    
        // Checks the dictionary, or return 0
        public static function __set_state($array) {
            $object = new self();
    
            // This takes advantage of PHP object invasion
            $object->values['a'] = $array['a'] ?? '0';
            $object->values['b'] = $array['b'] ?? '0';
            
            return $object;
        }
    }

?>
```

**[Documentation](https://www.php.net/manual/en/language.oop5.magic.php#object.set-state)**
## See Also

+ [PHP's mystical __set_state method](https://blog.thoughtlabs.com/blog/phps-mystical-__set_state-method)
+ [The __set_state Method](https://code.mu/en/php/manual/oop/method/set_state/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Magic Methods](magic-method.html)
+ [Object Invasion](object-invasion.html)
