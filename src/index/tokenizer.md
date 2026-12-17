# Tokenizer
The PHP Tokenizer is a built-in extension that breaks down PHP source code into its fundamental components called tokens. This lexical analysis step is the first phase of PHP's compilation pipeline.

The tokenizer converts raw PHP source code into a sequence of tokens such as ``T_VARIABLE``, ``T_STRING``, ``T_FUNCTION``, ``T_CLASS``, ``T_WHITESPACE``, ``T_COMMENT``, and many others. Each token represents a meaningful unit of the language.

Key use cases for the tokenizer:

+ Static analysis tools: ``PHPStan``, ``Psalm``, ``Mago``, and other analyzers use tokenization to parse code without executing it
+ Code formatting: PHP-CS-Fixer and similar tools rely on tokens to understand and transform code structure
+ Syntax highlighting: IDE and editors tokenize code for real-time highlighting
+ Code transformation: refactoring tools use token streams to safely rewrite code while preserving structure
+ Linting: syntax checkers detect errors by analyzing token sequences

PHP provides ``token_get_all()`` to obtain a token array from source code, and the ``token_name()`` function to map token IDs to human-readable names. The ``PhpToken`` class offers an object-oriented interface with methods like ``is()``, ``id()``, and ``text()`` for more convenient token manipulation.

The tokenizer handles PHP's full syntax including heredocs, nowdocs, attributes, and nested structures, producing a flat token stream that can be traversed sequentially.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tokenizer.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tokenizer.html","name":"Tokenizer","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"The PHP Tokenizer is a built-in extension that breaks down PHP source code into its fundamental components called tokens","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tokenizer.html"]}],"keywords":["engine","extension"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/token.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/phptoken.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/parser.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/ast.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lexical-analysis.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compiler.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/syntax.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/linting.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/reflection.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/code-formatter.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sca.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/antlr4.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/grammar.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/information-retrieval.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/multi-pass-algorithm.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/book.tokenizer.php"},{"@type":"CreativeWork","name":"A Beginner's Guide to the PHP Tokenizer Library for Code Parsing","url":"https:\/\/reintech.io\/blog\/beginners-guide-php-tokenizer-library-code-parsing"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"tokenizer"}]}]}</script>
```php
<?php

    // Tokenizing PHP source code
    $code = '<?php function hello(string $name): string { return "Hi " . $name; }';
    $tokens = token_get_all($code);

    foreach ($tokens as $token) {
        if (is_array($token)) {
            echo token_name($token[0]) . ' => ' . var_export($token[1], true) . "\n";
        } else {
            echo 'LITERAL => ' . var_export($token, true) . "\n";
        }
    }

    // Using PhpToken class (PHP 8.0+)
    $tokens = PhpToken::getAll($code);
    foreach ($tokens as $token) {
        if ($token->is(T_FUNCTION)) {
            echo 'Found function at position ' . $token->line . "\n";
        }
    }

?>
```

**[Documentation](https://www.php.net/manual/en/book.tokenizer.php)**
## See Also

+ [A Beginner's Guide to the PHP Tokenizer Library for Code Parsing](https://reintech.io/blog/beginners-guide-php-tokenizer-library-code-parsing)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [tokenizer](https://www.php.net/tokenizer)

## Related

+ [Token](token.html)
+ [Phptoken](phptoken.html)
+ [Parser](parser.html)
+ [Abstract Syntactic Tree (AST)](ast.html)
+ [Lexical Analysis](lexical-analysis.html)
+ [Compiler](compiler.html)
+ [Syntax](syntax.html)
+ [Linting](linting.html)
+ [Reflection](reflection.html)
+ [Code Formatter](code-formatter.html)
+ [Static Code Analysis (SCA)](sca.html)
+ [ANTLR4](antlr4.html)
+ [Grammar](grammar.html)
+ [Information Retrieval](information-retrieval.html)
+ [Multi-pass Algorithm](multi-pass-algorithm.html)
