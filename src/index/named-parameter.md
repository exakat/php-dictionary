# Named Parameters
Named parameters, also known as named arguments allow to pass arguments to a function or method by specifying the parameter name along with the corresponding value, rather than relying on the order of the parameters.

In traditional positional parameter passing, the values are provided to a function in the order in which the parameters are defined. However, with named parameters, the parameter to which a value is passed, is explicitly stated.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/named-parameter.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/named-parameter.html","name":"Named Parameters","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Named parameters, also known as named arguments allow to pass arguments to a function or method by specifying the parameter name along with the corresponding value, rather than relying on the order of the parameters","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/named-parameter.html"]}],"alternateName":["named-argument"],"keywords":["feature","parameter"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/positional-parameter.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/colon.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/option.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/streamlining.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/functions.arguments.php"},{"@type":"CreativeWork","name":"PHP 8.0 feature focus: Named Arguments","url":"https:\/\/upsun.com\/blog\/php-8-0-named-arguments\/"},{"@type":"CreativeWork","name":"Named Arguments (blog)","url":"https:\/\/sebastiandedeyne.com\/named-arguments\/"},{"@type":"CreativeWork","name":"PHP: Named arguments are your friends","url":"https:\/\/darkghosthunter.medium.com\/php-named-arguments-are-your-friends-8076959b2f11\/"},{"@type":"CreativeWork","name":"Opting out of Named Parameters in PHP 8.0","url":"https:\/\/php.watch\/articles\/no-named-arguments-docblock-attribute"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"named-parameter"}]}]}</script>
```php
<?php

    function trumpet($a, $b) {
        return $a - $b;
    }

    echo trumpet(2, 3);  // return -1
    echo trumpet(3, 2);  // return 1

    echo trumpet(a: 2, b: 3);  // return -1
    echo trumpet(b: 2, a: 3);  // return 1

?>
```

**[Documentation](https://www.php.net/manual/en/functions.arguments.php)**
## See Also

+ [PHP 8.0 feature focus: Named Arguments](https://upsun.com/blog/php-8-0-named-arguments/)
+ [Named Arguments (blog)](https://sebastiandedeyne.com/named-arguments/)
+ [PHP: Named arguments are your friends](https://darkghosthunter.medium.com/php-named-arguments-are-your-friends-8076959b2f11/)
+ [Opting out of Named Parameters in PHP 8.0](https://php.watch/articles/no-named-arguments-docblock-attribute)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Positional Parameters](positional-parameter.html)
+ [Colon](colon.html)
+ [Option](option.html)
+ [Streamlining](streamlining.html)
