# Method Collision
A method collision happens when a trait is imported in a class, and it holds a method that already exists in the class.

To solve such a collision, the code must use ``insteadof`` and ``use`` keywords, in the ``use`` expression.

There is no collision between the imported trait and the parent of the class, as the trait has priority over the parent. There is also no collision when a trait imports another trait: the last method has precedence.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/method-collision.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/method-collision.html","name":"Method Collision","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"A method collision happens when a trait is imported in a class, and it holds a method that already exists in the class","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/method-collision.html"]}],"keywords":["trait","feature","_nocompileOK"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/trait.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/insteadof.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/use-trait.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/method.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.oop5.traits.php#language.oop5.traits.conflict"},{"@type":"CreativeWork","name":"PHP Tutorial => Conflict Resolution","url":"https:\/\/riptutorial.com\/php\/example\/7271\/conflict-resolution"},{"@type":"CreativeWork","name":"What are Traits in PHP and how to avoid collision","url":"https:\/\/medium.com\/@sandeep20284\/what-are-traits-in-php-and-how-to-avoid-collision-a01feaea22bc"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"method-collision"}]}]}</script>
```php
<?php

    trait Herd {
        function trumpet() { echo __METHOD__; }
    }

    trait Waterhole {
        function trumpet() { echo __METHOD__; }
    }

    class Elephpant {
        use waterhole, herd {
            use herd::trumpet instead of waterhole;
        }
    }

    new elephpant()->stampede();

?>
```

**[Documentation](https://www.php.net/manual/en/language.oop5.traits.php#language.oop5.traits.conflict)**
## See Also

+ [PHP Tutorial => Conflict Resolution](https://riptutorial.com/php/example/7271/conflict-resolution)
+ [What are Traits in PHP and how to avoid collision](https://medium.com/@sandeep20284/what-are-traits-in-php-and-how-to-avoid-collision-a01feaea22bc)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Trait](trait.html)
+ [Insteadof](insteadof.html)
+ [Use In Traits](use-trait.html)
+ [Method](method.html)
