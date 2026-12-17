# Minification
Minification is the process to remove elements that are useless in a PHP code, without changing its execution.

For example, whitespaces and comments may be removed from PHP code: it makes the code much smaller, but also, less readable.

Minified code has a smaller footprint on the disk, and may be faster to load, read and process. Minifying has very limited impact on PHP code, and is not considered an optimisation technique.

Minification is applied successfully on HTML, CSS, SVG, XML, JSON, JavaScript, and image formats.

Minification may be used for obfuscation.

Unminify is the contrary of minifying.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/minification.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/minification.html","name":"Minification","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 11 Aug 2026 20:52:18 +0000","dateModified":"Tue, 11 Aug 2026 20:52:18 +0000","description":"Minification is the process to remove elements that are useless in a PHP code, without changing its execution","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/minification.html"]}],"alternateName":["minified","minify","unminify"],"keywords":["readability","optimisation"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/obfuscation.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Minification_(programming)"},{"@type":"CreativeWork","name":"Minify PHP: Should you do it? The Helpful Tools For it?","url":"https:\/\/rabbitloader.com\/articles\/minify-php\/"},{"@type":"CreativeWork","name":"PHP minify","url":"https:\/\/php-minify.com\/"},{"@type":"CreativeWork","name":"The State of Minification in PHP \u2013 How 1 Project Grew into 6","url":"https:\/\/dev.to\/hexydec\/the-state-of-minification-in-php-how-1-project-grew-into-6-536i"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"minification"}]}]}</script>
```php
<?php

    // minified version
    for($i=0; $i<10;++$i) { print "$i\n";}
    
    // minified version
    for($i = 0; $i < 10; ++$i) {
        // This displays a number
        print "$i\n";
    }
    
    // structure that cannot be minified
    echo 1 . 2; // displays 12 
    echo 1.2; // displays 1.2 

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Minification_(programming))**
## See Also

+ [Minify PHP: Should you do it? The Helpful Tools For it?](https://rabbitloader.com/articles/minify-php/)
+ [PHP minify](https://php-minify.com/)
+ [The State of Minification in PHP – How 1 Project Grew into 6](https://dev.to/hexydec/the-state-of-minification-in-php-how-1-project-grew-into-6-536i)

## Composer packages

+ [php-code-minifier/php-code-minifier](https://packagist.org/packages/php-code-minifier/php-code-minifier)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Obfuscation](obfuscation.html)

## Related packages

+ [php-code-minifier/php-code-minifier](https://packagist.org/packages/php-code-minifier/php-code-minifier)
