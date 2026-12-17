# Dead Code
Dead code refers to sections of code that are no longer executed or reachable during the program's execution. It includes any lines or blocks of code that do not contribute to the program's functionality or produce any observable results. Dead code can be the result of code modifications, changes in requirements, or mistakes during development.

Dead code is also known as unused code. It happens to any defined structure. Variables, methods, functions, classes, interfaces, etc..
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dead-code.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dead-code.html","name":"Dead Code","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Dead code refers to sections of code that are no longer executed or reachable during the program's execution","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dead-code.html"]}],"alternateName":["unused-code"],"keywords":["pattern","static analysis","dead code"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/zombie-code.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/analysis.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/habit.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/legacy.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/unreachable-code.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Dead_code"},{"@type":"CreativeWork","name":"Delete unused code (and how to retrieve it)","url":"https:\/\/understandlegacycode.com\/blog\/delete-unused-code\/"},{"@type":"CreativeWork","name":"The Art of Code Deletion: Why Removing Code Makes You a Better Developer","url":"https:\/\/dev.to\/adamgolan\/the-art-of-code-deletion-why-removing-code-makes-you-a-better-developer-3cm"},{"@type":"CreativeWork","name":"Unused code detector \u2014 How to make your PHP code cleaner","url":"https:\/\/medium.com\/@pogulailo\/unused-code-detector-how-to-make-your-php-code-cleaner-50e6f5cb4109"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"dead-code"}]}]}</script>
```php
<?php

    // stampede is dead code : never executed
    function stampede() { echo 'World'; }

    // trumpet() is alive code : it is executed
    function trumpet() { echo 'Hello'; }

    echo trumpet();

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Dead_code)**
## See Also

+ [Delete unused code (and how to retrieve it)](https://understandlegacycode.com/blog/delete-unused-code/)
+ [The Art of Code Deletion: Why Removing Code Makes You a Better Developer](https://dev.to/adamgolan/the-art-of-code-deletion-why-removing-code-makes-you-a-better-developer-3cm)
+ [Unused code detector — How to make your PHP code cleaner](https://medium.com/@pogulailo/unused-code-detector-how-to-make-your-php-code-cleaner-50e6f5cb4109)

## Composer packages

+ [scheb/tombstone](https://packagist.org/packages/scheb/tombstone)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Zombie Code](zombie-code.html)
+ [Analysis](analysis.html)
+ [Habit](habit.html)
+ [Legacy](legacy.html)
+ [Unreachable Code](unreachable-code.html)

## Related packages

+ [scheb/tombstone](https://packagist.org/packages/scheb/tombstone)
