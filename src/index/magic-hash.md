# Magic Hash
A magic hash is a hash string which is mistakenly compared to another hash. 

In the example below, the same ``MD5`` hash is taken for two distinct strings, which ends up being identical, per ``==``. 

In reality, the two hashes are different strings: ``0e462097431906509019562988736854`` and ``0e830400451993494058024219903391`` respectively. When they are compared, as strings, PHP identifies the initial 0 of the strings, and assume the comparison should be an integer comparison.

Each string is turned into a int, which are 0 in both cases. Hence, the comparison succeeds, yet it wrong.

The protection against magic hashes is to use the identity operator ``===``, rather than the equality. It makes a type comparison and do not apply type juggling, which leads to the two hashes above different. 

This example is applicable with any hash algorithm which produces a string that starts with 0. Check the magic hash repository for examples with ``SHA256``, ``HAVAL``, ``PHOTON``, ``RIPEMD`` or ``SPONGENT``.

There are PHP functions and operators that perform safe comparisons ,such as ``===``, ``!==`` and ``hash_equals()``.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-hash.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-hash.html","name":"Magic Hash","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"A magic hash is a hash string which is mistakenly compared to another hash","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-hash.html"]}],"alternateName":["magic-hashes"],"keywords":["classic bug","security"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/hash.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/comparison.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-juggling.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-byte.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/github.com\/spaze\/hashes"},{"@type":"CreativeWork","name":"Magic Hashes","url":"https:\/\/www.whitehatsec.com\/blog\/magic-hashes\/"},{"@type":"CreativeWork","name":"Can you find the bug in this piece of php code?","url":"https:\/\/dev.to\/nombrekeff\/can-you-find-the-bug-in-this-piece-of-php-code-g7l"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"magic-hash"}]}]}</script>
```php
<?php

    var_dump(md5('240610708') == md5('QNKCDZO'));
    
    //md5('240610708')
    //0e462097431906509019562988736854
    //md5('QNKCDZO')
    //0e830400451993494058024219903391

?>
```

**[Documentation](https://github.com/spaze/hashes)**
## See Also

+ [Magic Hashes](https://www.whitehatsec.com/blog/magic-hashes/)
+ [Can you find the bug in this piece of php code?](https://dev.to/nombrekeff/can-you-find-the-bug-in-this-piece-of-php-code-g7l)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Hash](hash.html)
+ [Comparison](comparison.html)
+ [Type Juggling](type-juggling.html)
+ [Magic Bytes](magic-byte.html)
