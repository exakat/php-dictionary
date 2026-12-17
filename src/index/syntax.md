# Syntax
Syntax refers to the set of rules that defines the structure of valid PHP code.

For example, there is the object syntax, around the ``->`` and ``::`` operators, and the array syntax, around ``[index]`` operator. 

Syntax must be lintable for a PHP script to be executable. Otherwise, it creates a syntax error. Yet, a lintable syntax does not always mean the code is executable: it may yield an execution error. It is not always obvious which syntax is not executable.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/syntax.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/syntax.html","name":"Syntax","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Syntax refers to the set of rules that defines the structure of valid PHP code","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/syntax.html"]}],"keywords":["source code","feature","_nocompileOK"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/syntax-error.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/constant-expression.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pattern-matching.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/transpile.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/goto.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/grammar.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tokenizer.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/try-catch.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.basic-syntax.php"},{"@type":"CreativeWork","name":"Syntax (programming languages) - Wikipedia","url":"https:\/\/en.wikipedia.org\/wiki\/Syntax_(programming_languages)"},{"@type":"CreativeWork","name":"Semantics (computer science) - Wikipedia","url":"https:\/\/en.wikipedia.org\/wiki\/Semantics_(computer_science)"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"syntax"}]}]}</script>
```php
<?php

    A = B C; // syntax error, 'C' is not valid. 
    
    clone 1; // not a syntax error
    
    $array = ['a' => 1, 'b' => 2, 'c' => 3];
    echo $array['a']; // 1
    
    $object = (object) $array;
    echo $object->a; // 1
    echo $object['a']; // no syntax error, error at execution
    
    //valid syntax
    function trumpet($trunk) {
        print $trunk;
    }

    //valid call
    trumpet(3);

    //invalid call
    trumpet([]);

?>
```

**[Documentation](https://www.php.net/manual/en/language.basic-syntax.php)**
## See Also

+ [Syntax (programming languages) - Wikipedia](https://en.wikipedia.org/wiki/Syntax_(programming_languages))
+ [Semantics (computer science) - Wikipedia](https://en.wikipedia.org/wiki/Semantics_(computer_science))

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Syntax Error](syntax-error.html)
+ [Constant Expression](constant-expression.html)
+ [Pattern Matching](pattern-matching.html)
+ [Transpile](transpile.html)
+ [Goto](goto.html)
+ [Grammar](grammar.html)
+ [Tokenizer](tokenizer.html)
+ [Try-catch](try-catch.html)
