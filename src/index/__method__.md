# \_\_METHOD\_\_
``__METHOD__`` holds the current method or function name.

The method name includes the namespace and the class it was declared in, e.g. ``N\X::foo``. It also uses the definition's case.

When used inside a method, ``__METHOD__`` is the name of the method it is used in. When used outside a function, this constant holds an empty string, and does not emit any warning.

``__METHOD__`` and ``__FUNCTION__`` are almost identical.

This constant is written in uppercase, by convention. It is case insensitive, and may be used with any combination of uppercase and lower case. 
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__method__.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__method__.html","name":"__METHOD__","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"__METHOD__ holds the current method or function name","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__method__.html"]}],"keywords":["magic constant"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-constant.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__file__.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__class__.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__function__.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__trait__.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.constants.magic.php"},{"@type":"CreativeWork","name":"Magic Methods and Predefined Constants in PHP","url":"https:\/\/www.sitepoint.com\/magic-methods-and-predefined-constants-in-php\/"},{"@type":"CreativeWork","name":"PHP - Magic Constants - Tutorialspoint","url":"https:\/\/www.tutorialspoint.com\/php\/php_magic_constants.htm"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"__method__"}]}]}</script>
```php
<?php

    function trumpet() {
        echo __METHOD__; // trumpet
    }

    function STAMPEDE() {
        echo __method__; // STAMPEDE
    }

    class Elephpant {
        function trumpet() {
            echo __METHOD__; // trumpet
        }
    }

    trumpet();
    (new Elephpant)->trumpet();

?>
```

**[Documentation](https://www.php.net/manual/en/language.constants.magic.php)**
## See Also

+ [Magic Methods and Predefined Constants in PHP](https://www.sitepoint.com/magic-methods-and-predefined-constants-in-php/)
+ [PHP - Magic Constants - Tutorialspoint](https://www.tutorialspoint.com/php/php_magic_constants.htm)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Magic Constants](magic-constant.html)
+ [\_\_FILE\_\_](__file__.html)
+ [\_\_CLASS\_\_](__class__.html)
+ [\_\_FUNCTION\_\_](__function__.html)
+ [\_\_TRAIT\_\_](__trait__.html)
