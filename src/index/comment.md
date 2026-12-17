# Comments
PHP comments are used to add explanatory notes or annotations within the code. Comments are not executed by the PHP interpreter; they are purely for documentation purposes, and they help the readers understand the code better. PHP supports two main types of comments:

Single-line comments: these are comments that span only one line. They are typically used for brief explanations or annotations within the code. Single-line comments can be created using either double slashes ``//`` or a hash symbol ``#``.

Multi-line comments: these are comments that can span multiple lines, allowing for more extensive explanations or commenting out large sections of code. Multi-line comments are enclosed within ``/*`` and ``*/``.

It's important to note that comments do not affect the execution of the PHP code; they are ignored by the PHP interpreter: in fact, they are omitted at parsing time, before execution. Comments are primarily for developers and maintainers of the code to understand its purpose, logic, or any special considerations. Well-documented code with meaningful comments can make it easier to read, understand, and maintain applications.

Comments may be formalized with a specific syntax, and create automated instruction for other application. For example, phpdoc comments are providing extra information with a specific syntax.

As a side feature, comments may also be started with the Unicode #️⃣️ character.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/comment.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/comment.html","name":"Comments","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 16 Jun 2026 15:00:24 +0000","dateModified":"Tue, 16 Jun 2026 15:00:24 +0000","description":"PHP comments are used to add explanatory notes or annotations within the code","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/comment.html"]}],"keywords":["syntax"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/phpdoc.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/documentation.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pound.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/explanation.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/hash-character.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/star.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/todo.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/markdown.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.basic-syntax.comments.php"},{"@type":"CreativeWork","name":"PHP Comments","url":"https:\/\/flatcoding.com\/tutorials\/php-programming\/php-comments\/"},{"@type":"CreativeWork","name":"PHP Comment","url":"https:\/\/www.phptutorial.net\/php-tutorial\/php-comments\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"comment"}]}]}</script>
```php
<?php

// This is a single-line comment
$variable = 42; // Assign a value to $variable
# Another single-line comment

    /*
    This is a multi-line comment.
    It can span multiple lines and is often used for
    longer explanations or for commenting out sections of code.
    */

    $variable = 43; 
    
    #️⃣️ One line comment

?>
```

**[Documentation](https://www.php.net/manual/en/language.basic-syntax.comments.php)**
## See Also

+ [PHP Comments](https://flatcoding.com/tutorials/php-programming/php-comments/)
+ [PHP Comment](https://www.phptutorial.net/php-tutorial/php-comments/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [PHPdoc](phpdoc.html)
+ [Documentation](documentation.html)
+ [Pound #](pound.html)
+ [Explanation](explanation.html)
+ [Hash #](hash-character.html)
+ [Star \*](star.html)
+ [TODO](todo.html)
+ [Markdown](markdown.html)
