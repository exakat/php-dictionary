# Lazy Objects
Lazy objects are an application of lazy-loading, directly available in the PHP engine, and available as an engine feature since PHP 8.4.

The traditional way to create an object is to use ``new``. The object is immediately created, and then, accessed later if needed.

Lazy objects defer the actual instantiation of the object until it is actually accessed. Nothing happens until the object is used. In the case of large applications, where lots of services or assets are created systematically, lazy objects postpone initialization, and may even skip it entirely if it is not needed. 

Lazy objects are good for objects that take a lot of resources to initialize, or when there are lots of such objects, with a good proportion of them not being used, in the end.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lazy-objects.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lazy-objects.html","name":"Lazy Objects","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Lazy objects are an application of lazy-loading, directly available in the PHP engine, and available as an engine feature since PHP 8","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lazy-objects.html"]}],"keywords":["object","feature","rfc"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lazy-loading.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/class.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/proxy-class.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/proxy.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/wiki.php.net\/rfc\/lazy-objects"},{"@type":"CreativeWork","name":"Lazy objects in PHP 8.4","url":"https:\/\/chrastecky.dev\/programming\/lazy-objects-in-php-8-4"},{"@type":"CreativeWork","name":"Using PHP 8.4's Lazy Objects","url":"https:\/\/www.phparch.com\/2025\/01\/using-php-8-4s-lazy-objects\/"},{"@type":"CreativeWork","name":"PHP Object Lazy-Loading is More Than What You Think","url":"https:\/\/jolicode.com\/blog\/php-object-lazy-loading-is-more-than-what-you-think"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"lazy-objects"}]}]}</script>
```php
<?php

    // taken from the RFC (https://wiki.php.net/rfc/lazy-objects)
    class Elephpant
    {
        public function __construct(private int $trunkLength)
        {
            // Heavy initialization logic here.
        }

        // ...
    }

    $initializer = static function (Elephpant $ghost): void {
        $ghost->__construct(123);
    };

    $reflector = new ReflectionClass(Elephpant::class);
    $object = $reflector->newLazyGhost($initializer);
     
    // At this point, $object is a lazy ghost object.

?>
```

**[Documentation](https://wiki.php.net/rfc/lazy-objects)**
## See Also

+ [Lazy objects in PHP 8.4](https://chrastecky.dev/programming/lazy-objects-in-php-8-4)
+ [Using PHP 8.4's Lazy Objects](https://www.phparch.com/2025/01/using-php-8-4s-lazy-objects/)
+ [PHP Object Lazy-Loading is More Than What You Think](https://jolicode.com/blog/php-object-lazy-loading-is-more-than-what-you-think)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Lazy Loading](lazy-loading.html)
+ [Class](class.html)
+ [Proxy Class](proxy-class.html)
+ [Proxy](proxy.html)
+ [Object](object.html)
