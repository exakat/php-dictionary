# Constructor
The constructor is a magic method in a class, which is called at instantiation of an object, with the provided arguments. It is called ``__construct``.

The constructor is an optional method: a class may be created without it. Though, it is very common to have it. 

Parent's constructor are not automatically called, when a child class defines a constructor. They have to be called explicitly. 

When a class has a parent, with a constructor, and not constructor itself, then the parent constructor is automatically called, by inheritance.

A constructor may have a visibility, and be not available to the outside. In particular, when creating named constructors, the magic method ``__construct`` is usually made ``private`` and object instantiation happens in a static method of that same class.

<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/constructor.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/constructor.html","name":"Constructor","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"The constructor is a magic method in a class, which is called at instantiation of an object, with the provided arguments","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/constructor.html"]}],"alternateName":["__construct"],"keywords":["concept","oop","method type"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/destructor.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/inheritance.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/visibility.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/named-constructor.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/autowiring.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/instance.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/promoted-property.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.oop5.decon.php"},{"@type":"CreativeWork","name":"What and Why We Should Use PHP Constructors","url":"https:\/\/laracasts.com\/discuss\/channels\/php\/what-and-why-we-should-use-php-constructors"},{"@type":"CreativeWork","name":"PHP OOP Constructor: How It Works in a Class with Examples","url":"https:\/\/flatcoding.com\/tutorials\/php\/php-oop-constructors-guide\/"},{"@type":"CreativeWork","name":"Constructor in PHP: Syntax, Types, Examples","url":"https:\/\/www.scientecheasy.com\/2025\/11\/constructor-in-php.html\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"constructor"}]}]}</script>
```php
<?php

    class Elephpant {
        private $trunkLength;

        function __construct($value) {
            $this->trunkLength = $value;
        }
    }

    $elephpant = new Elephpant(1);

?>
```

**[Documentation](https://www.php.net/manual/en/language.oop5.decon.php)**
## See Also

+ [What and Why We Should Use PHP Constructors](https://laracasts.com/discuss/channels/php/what-and-why-we-should-use-php-constructors)
+ [PHP OOP Constructor: How It Works in a Class with Examples](https://flatcoding.com/tutorials/php/php-oop-constructors-guide/)
+ [Constructor in PHP: Syntax, Types, Examples](https://www.scientecheasy.com/2025/11/constructor-in-php.html/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Destructor](destructor.html)
+ [Inheritance](inheritance.html)
+ [Visibility](visibility.html)
+ [Named Constructors](named-constructor.html)
+ [Autowiring](autowiring.html)
+ [instance](instance.html)
+ [Promoted Properties](promoted-property.html)
