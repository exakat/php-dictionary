# iterator\_to\_array()
``iterator_to_array()`` converts Iterators and Generators into an array. The iterator is entirely run, and each yielded value is stored in the resulting array.

While iterators play a similar role to arrays, they are not typed the same way. Sometimes, it might be necessary to pass an array rather than the iterator to a method. 

``iterator_to_array()`` may use a lot of memory: iterators often save memory by emitting values one by one, instead of creating them before running some more code. Here, ``iterator_to_array()`` runs the iterator and creates the values before the next step.

``iterator_to_array()`` attempts to run infinite generators, until PHP runs out of memory.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/iterator_to_array.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/iterator_to_array.html","name":"iterator_to_array()","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"iterator_to_array() converts Iterators and Generators into an array","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/iterator_to_array.html"]}],"keywords":["native function"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/iterator.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/yield-generator.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/yield.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/arrayobject.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/function.iterator-to-array.php"},{"@type":"CreativeWork","name":"Iterator (Wikipedia)","url":"https:\/\/en.wikipedia.org\/wiki\/Iterator"},{"@type":"CreativeWork","name":"Generator overview","url":"https:\/\/www.php.net\/manual\/en\/language.generators.overview.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"iterator_to_array"}]}]}</script>
```php
<?php

    function trumpet(): Generator {
        yield 1;
        yield 2;
        yield 3;
    }

    print_r(iterator_to_array(trumpet()));

?>
```

**[Documentation](https://www.php.net/manual/en/function.iterator-to-array.php)**
## See Also

+ [Iterator (Wikipedia)](https://en.wikipedia.org/wiki/Iterator)
+ [Generator overview](https://www.php.net/manual/en/language.generators.overview.php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Iterator](iterator.html)
+ [Array, []](array.html)
+ [Yield Generator](yield-generator.html)
+ [Yield](yield.html)
+ [ArrayObject](arrayobject.html)
