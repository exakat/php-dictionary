# String
A string is series of characters, where a character is the same as a byte. This means that PHP only supports a 256-character set, and hence does not offer native Unicode support.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/string.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/string.html","name":"String","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"A string is series of characters, where a character is the same as a byte","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/string.html"]}],"keywords":["scalar","feature"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/stringable.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/single-quote.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/double-quote.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/magic-method.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sprintf.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/concatenation.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/curly-bracket.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/format.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/heredoc.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/interpolation.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nowdoc.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/string-interpolation.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/case-sensitivity.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/negative-index.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/scalar-type.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/printf.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/backedenum.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/callback.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/empty-string.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/native-type.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/escape-character.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/file_get_contents.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/offset.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/text.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/slug.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/string-increment.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/strtolower.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/strtoupper.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/operator.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php_eol.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/regex.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/str_replace.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/strtr.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.types.string.php"},{"@type":"CreativeWork","name":"Character Encoding for PHP Developers: Unicode, UTF-8 and ASCII","url":"https:\/\/www.honeybadger.io\/blog\/php-character-encoding-unicode-utf8-ascii\/"},{"@type":"CreativeWork","name":"PHP 8.0: New Stringable interface","url":"https:\/\/php.watch\/versions\/8.0\/stringable"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"string"}]}]}</script>
```php
<?php

$string = 'Hello world';

?>
```

**[Documentation](https://www.php.net/manual/en/language.types.string.php)**
## See Also

+ [Character Encoding for PHP Developers: Unicode, UTF-8 and ASCII](https://www.honeybadger.io/blog/php-character-encoding-unicode-utf8-ascii/)
+ [PHP 8.0: New Stringable interface](https://php.watch/versions/8.0/stringable)

## Composer packages

+ [symfony/string](https://packagist.org/packages/symfony/string)
+ [voku/stringy](https://packagist.org/packages/voku/stringy)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Stringable](stringable.html)
+ [Single Quotes Strings](single-quote.html)
+ [Double Quotes Strings](double-quote.html)
+ [Magic Methods](magic-method.html)
+ [sprintf](sprintf.html)
+ [Concatenation \\.](concatenation.html)
+ [Curly Brackets](curly-bracket.html)
+ [Format](format.html)
+ [Heredocs](heredoc.html)
+ [Interpolation](interpolation.html)
+ [Nowdocs](nowdoc.html)
+ [String Interpolation](string-interpolation.html)
+ [Case Sensitivity](case-sensitivity.html)
+ [Negative Index](negative-index.html)
+ [Scalar Types](scalar-type.html)
+ [printf()](printf.html)
+ [BackedEnum](backedenum.html)
+ [Callbacks](callback.html)
+ [Empty String](empty-string.html)
+ [PHP Natives](native-type.html)
+ [Escape Character](escape-character.html)
+ [file\_get\_contents()](file_get_contents.html)
+ [Offset](offset.html)
+ [Text](text.html)
+ [Slug](slug.html)
+ [String Increment](string-increment.html)
+ [strtolower()](strtolower.html)
+ [strtoupper()](strtoupper.html)
+ [Operators](operator.html)
+ [PHP\_EOL](php_eol.html)
+ [Regular Expression](regex.html)
+ [str\_replace()](str_replace.html)
+ [strtr()](strtr.html)

## Related packages

+ [symfony/string](https://packagist.org/packages/symfony/string)
+ [voku/stringy](https://packagist.org/packages/voku/stringy)
