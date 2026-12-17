# Pipe Operator ``|>``
The pipe operator is ``|>``. It chains calls from methods from left to right, using the result of the first method as the only argument of the next method.

The pipe operator is compatible with every form of PHP callable: string, arrays, first class callable, closures, arrow functions with parenthesis, etc. 

Pipe operator is not compatible with references. 

The pipe operator should not be mistaken with the ``|`` pipe logical operator, which combines two values with a ``or`` logic.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pipe-operator.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pipe-operator.html","name":"Pipe Operator ``|>``","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Fri, 07 Aug 2026 15:00:46 +0000","dateModified":"Fri, 07 Aug 2026 15:00:46 +0000","description":"The pipe operator is |>","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pipe-operator.html"]}],"keywords":["operator"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/logical-operator.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/wiki.php.net\/rfc\/pipe-operator-v3"},{"@type":"CreativeWork","name":"PHP 8.5: Pipe operator (|>)","url":"https:\/\/php.watch\/versions\/8.5\/pipe-operator"},{"@type":"CreativeWork","name":"Introducing Piper: array and string manipulation with the pipe operator","url":"https:\/\/spatie.be\/blog\/introducing-piper"},{"@type":"CreativeWork","name":"My thoughts on Spatie\/Piper","url":"https:\/\/dev.to\/xwero\/my-thoughts-on-spatiepiper-1ej7"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"pipe-operator"}]}]}</script>
```php
<?php

    $result = abc |> trim(...) |> 'strtoupper'; // 'ABC'

?>
```

**[Documentation](https://wiki.php.net/rfc/pipe-operator-v3)**
## See Also

+ [PHP 8.5: Pipe operator (|>)](https://php.watch/versions/8.5/pipe-operator)
+ [Introducing Piper: array and string manipulation with the pipe operator](https://spatie.be/blog/introducing-piper)
+ [My thoughts on Spatie/Piper](https://dev.to/xwero/my-thoughts-on-spatiepiper-1ej7)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Logical Operators](logical-operator.html)
