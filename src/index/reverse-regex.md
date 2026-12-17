# Reverse Regex
A reverse regex is a library that produces a string based on a regex. The resulting string satisfies the regex.

Such a tool is good for testing, so as to find possible regexploits, or simple loopholes in the original regex.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/reverse-regex.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/reverse-regex.html","name":"Reverse Regex","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 11 Aug 2026 21:01:45 +0000","dateModified":"Tue, 11 Aug 2026 21:01:45 +0000","description":"A reverse regex is a library that produces a string based on a regex","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/reverse-regex.html"]}],"keywords":["library","dataset","noSeeAlso"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/regex.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/preg_match"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"reverse-regex"}]}]}</script>
```php
<?php

    preg_match('/(foo)(bar)(baz)/', 'foobarbaz', $matches, PREG_OFFSET_CAPTURE);
    print_r($matches);

?>
```

**[Documentation](https://www.php.net/preg_match)**
## Composer packages

+ [icomefromthenet/reverseregex](https://packagist.org/packages/icomefromthenet/reverseregex)
+ [pointybeard/reverse-regex](https://packagist.org/packages/pointybeard/reverse-regex)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Regular Expression](regex.html)

## Related packages

+ [icomefromthenet/reverseregex](https://packagist.org/packages/icomefromthenet/reverseregex)
+ [pointybeard/reverse-regex](https://packagist.org/packages/pointybeard/reverse-regex)
