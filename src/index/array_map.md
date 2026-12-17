# array\_map()
``array_map()`` is a PHP native function that applies a closure to every element of an array.

``array_map()`` uses the first argument as the callback, and the following subsequent arguments as one argument of that closure each. Any missing value in an array is assigned as ``null``, while a missing argument is a fatal error.

``array_map()`` only provides the value in the array, and not the related key: this should be done with ``array_walk()``.

<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array_map.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array_map.html","name":"array_map()","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Fri, 06 Nov 2026 20:43:41 +0000","dateModified":"Fri, 06 Nov 2026 20:43:41 +0000","description":"array_map() is a PHP native function that applies a closure to every element of an array","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array_map.html"]}],"keywords":["native function","arbitrary number of argument"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array_walk.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array-zip.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array_change_key_case.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array_filter.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/list-comprehension.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/function.array-map.php"},{"@type":"CreativeWork","name":"PHP array_map Function: How to Transform Arrays with Examples","url":"https:\/\/flatcoding.com\/tutorials\/php\/array_map\/"},{"@type":"CreativeWork","name":"PHP array_map for associative array","url":"https:\/\/inspector.dev\/php-array_map-for-associative-array-fast-tips\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"array_map"}]}]}</script>
```php
<?php

    function square($number) { return $number * $number; }

    $array = [1,2,3];
    $squared = array_map(square(...), $array);
    // [1, 4, 9];

    function squareSum($first, $second) { return $first ** 2 + $second ** 2; }

    $squareSums = array_map(squareSum(...), [1, 2, 3], [4, 5]); // array_map uses the longest array

?>
```

**[Documentation](https://www.php.net/manual/en/function.array-map.php)**
## See Also

+ [PHP array_map Function: How to Transform Arrays with Examples](https://flatcoding.com/tutorials/php/array_map/)
+ [PHP array_map for associative array](https://inspector.dev/php-array_map-for-associative-array-fast-tips/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [array\_walk()](array_walk.html)
+ [Array Zip](array-zip.html)
+ [array\_change\_key\_case()](array_change_key_case.html)
+ [array\_filter()](array_filter.html)
+ [List Comprehension](list-comprehension.html)
