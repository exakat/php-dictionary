# One Liner
A one-liner refers to a concise and often single expression that accomplishes a specific task. It's a shorthand way of expressing functionality in a compact form. 

One-liners are supposed to fit on one line. The line is also supposed to be limited in size.

One-liners tend to pack a lot of operations in one expression. When used aggressively, one-liners become less readable, and more complex.

Some commands have a short and a long syntax, such as ``if-then-else`` and the ternary operator ``condition ? then : else``.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/one-liner.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/one-liner.html","name":"One Liner","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Mon, 24 Aug 2026 07:40:51 +0000","dateModified":"Mon, 24 Aug 2026 07:40:51 +0000","description":"A one-liner refers to a concise and often single expression that accomplishes a specific task","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/one-liner.html"]}],"keywords":["_spacecolonOK","syntax","folklore"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/webshell.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/golf.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/One-liner_program"},{"@type":"CreativeWork","name":"Avoiding one-liners in PHP","url":"https:\/\/localheinz.com\/articles\/2023\/03\/18\/avoiding-one-liners-in-php\/"},{"@type":"CreativeWork","name":"Deconstructing PHP \u2018One-liner\u2019 Webshells","url":"https:\/\/tanzilr.medium.com\/decontructing-php-one-liner-webshells-625f6cbb96ff"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"one-liner"}]}]}</script>
```php
<?php

    // one-liner
    $condition ? doSomething() : doSomethingElse();
    
    // equivalent to above, not a one liner
    if ($condition) {
        doSomething();
    } else {
        doSomethingElse();
    }

?>
```

**[Documentation](https://en.wikipedia.org/wiki/One-liner_program)**
## See Also

+ [Avoiding one-liners in PHP](https://localheinz.com/articles/2023/03/18/avoiding-one-liners-in-php/)
+ [Deconstructing PHP ‘One-liner’ Webshells](https://tanzilr.medium.com/decontructing-php-one-liner-webshells-625f6cbb96ff)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Webshell](webshell.html)
+ [Golf](golf.html)
