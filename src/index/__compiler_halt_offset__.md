# \_\_COMPILER\_HALT\_OFFSET\_\_
``__COMPILER_HALT_OFFSET__`` holds the byte offset, in the source file, of the position immediately following the ``__halt_compiler();`` token.

This constant is an ``int``. It is defined only if the file contains a ``__halt_compiler()`` construct. Its value is the position at which the data embedded after the construct starts.

This constant is written in uppercase, by convention. It is case insensitive, and may be used with any combination of uppercase and lowercase.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__compiler_halt_offset__.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__compiler_halt_offset__.html","name":"__COMPILER_HALT_OFFSET__","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:30 +0000","dateModified":"Thu, 17 Dec 2026 11:11:30 +0000","description":"__COMPILER_HALT_OFFSET__ holds the byte offset, in the source file, of the position immediately following the __halt_compiler()","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__compiler_halt_offset__.html"]}],"keywords":["magic constant"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-constant.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__halt_compiler.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/__file__.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.constants.magic.php"},{"@type":"CreativeWork","name":"PHP Magic Constants - Tutorial Republic","url":"https:\/\/www.tutorialrepublic.com\/php-tutorial\/php-magic-constants.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"__compiler_halt_offset__"}]}]}</script>
```php
<?php

    // adapted from the manual
    $fp = fopen(__FILE__, 'r');

    // seek the file pointer to the data, after __halt_compiler();
    fseek($fp, __COMPILER_HALT_OFFSET__);

    // read the data
    var_dump(stream_get_contents($fp));

    __halt_compiler(); This part of the file is read by the script.
```

**[Documentation](https://www.php.net/manual/en/language.constants.magic.php)**
## See Also

+ [PHP Magic Constants - Tutorial Republic](https://www.tutorialrepublic.com/php-tutorial/php-magic-constants.php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Magic Constants](magic-constant.html)
+ [\_\_halt\_compiler()](__halt_compiler.html)
+ [\_\_FILE\_\_](__file__.html)
