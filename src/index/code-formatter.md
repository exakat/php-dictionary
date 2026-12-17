# Code Formatter
A code formatter is an automated tool that apply coding conventions to the source code. 

It may, for example, move the opening bracket of a block on the name of the signature or below; it may add a space between a cast operator and its expression; etc.

Code formatters modifies the presentation of the code, and do not change the underlying execution of it: although, some of the coding conventions may cross that line. For example, rewriting ``!=`` clauses to ``==`` in ``ifthen`` usually leads to voluminous modifications.

Some code formatters only report specifications violations. Others apply corrections automatically.

Popular coding conventions are ``PSR-12``, or per framework, such as ``Symfony Coding Standard``, ``CakePHP``, ``CodeIgniter``, ``Wordpress``, etc.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/code-formatter.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/code-formatter.html","name":"Code Formatter","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"A code formatter is an automated tool that apply coding conventions to the source code","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/code-formatter.html"]}],"keywords":["quality"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/psr.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Prettyprint"},{"@type":"CreativeWork","name":"A curated list of code formatters","url":"https:\/\/github.com\/rishirdua\/awesome-code-formatters"},{"@type":"CreativeWork","name":"PHP-Styler: A Back-To-Formula Rewrite","url":"https:\/\/paul-m-jones.com\/post\/2026\/04\/24\/php-styler-a-back-to-formula-rewrite\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"code-formatter"}]}]}</script>
```php
<?php

    // two distinct coding conventions.
    function trumpet() { return 1; }

    function forage()
    {
        return 2;
    }

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Prettyprint)**
## See Also

+ [A curated list of code formatters](https://github.com/rishirdua/awesome-code-formatters)
+ [PHP-Styler: A Back-To-Formula Rewrite](https://paul-m-jones.com/post/2026/04/24/php-styler-a-back-to-formula-rewrite/)

## Composer packages

+ [lkrms/pretty-php](https://packagist.org/packages/lkrms/pretty-php)
+ [friendsofphp/php-cs-fixer](https://packagist.org/packages/friendsofphp/php-cs-fixer)
+ [squizlabs/php_codesniffer](https://packagist.org/packages/squizlabs/php_codesniffer)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [PHP Standards Recommendations (PSR)](psr.html)

## Related packages

+ [lkrms/pretty-php](https://packagist.org/packages/lkrms/pretty-php)
+ [friendsofphp/php-cs-fixer](https://packagist.org/packages/friendsofphp/php-cs-fixer)
+ [squizlabs/php_codesniffer](https://packagist.org/packages/squizlabs/php_codesniffer)
