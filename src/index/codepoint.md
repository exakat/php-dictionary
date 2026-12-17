# Codepoint
A code point is a numerical value that represents a specific character in an encoding system, such as Unicode. Each character, symbol, or control command in a character set is assigned a unique code point, allowing it to be stored and transmitted in digital systems.

In Unicode, code points are written as U+ followed by a hexadecimal number. For example, the character ``A`` has the code point ``U+0041``.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/codepoint.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/codepoint.html","name":"Codepoint","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 09 Jul 2026 08:58:23 +0000","dateModified":"Thu, 09 Jul 2026 08:58:23 +0000","description":"A code point is a numerical value that represents a specific character in an encoding system, such as Unicode","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/codepoint.html"]}],"keywords":["character"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/unicode.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/escape-sequence.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Code_point"},{"@type":"CreativeWork","name":"Code point","url":"https:\/\/developer.mozilla.org\/en-US\/docs\/Glossary\/Code_point"},{"@type":"CreativeWork","name":"Unicode 14.0","url":"https:\/\/www.unicode.org\/versions\/Unicode14.0.0\/ch02.pdf#G25564"},{"@type":"CreativeWork","name":"All the unicode codepoints","url":"https:\/\/codepoints.net\/?lang=en"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.43","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"codepoint"}]}]}</script>
```php
<?php

    // The ElePHPant code point
    echo $unicodeChar = "\u{1F418}"; //🐘

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Code_point)**
## See Also

+ [Code point](https://developer.mozilla.org/en-US/docs/Glossary/Code_point)
+ [Unicode 14.0](https://www.unicode.org/versions/Unicode14.0.0/ch02.pdf#G25564)
+ [All the unicode codepoints](https://codepoints.net/?lang=en)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [mbstring](https://www.php.net/mbstring)

## Related

+ [Unicode](unicode.html)
+ [Escape Sequences](escape-sequence.html)
