# Callstack
Every time a function, or method, is called, PHP enters a new context. When the function call is finished, PHP exits that context. To keep track of the previous contexts, PHP stores them in a stack: that way, it pops the last context, and goes on.

The callstack is usually not visible explicitly. It may be accessed with the function ``debug_print_backtrace()``, for debugging purposes. 

The callstack is an important element of the execution path of PHP. In particular, the callstack should not be too deep. There are also means to limit the depth of the callstack, to avoid running into infinite recursions.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/callstack.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/callstack.html","name":"Callstack","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Every time a function, or method, is called, PHP enters a new context","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/callstack.html"]}],"keywords":["internals","debug"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/stack.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/backtrace.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/debug.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/depth.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Call_stack"},{"@type":"CreativeWork","name":"PHP: debug_backtrace vs. debugger call stack","url":"https:\/\/medium.com\/@rob.fulwell\/php-debug-backtrace-vs-debugger-call-stack-e13dbeebde71"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"callstack"}]}]}</script>
```php
<?php

function migrate() {
    trumpet();
}

function trumpet() {
    forage();
}

function forage() {
    debug_print_backtrace();
}

migrate();

// Displays
// #0 /in/lkZjr(8): forage()
// #1 /in/lkZjr(4): trumpet()
// #2 /in/lkZjr(15): migrate()
?>
```

**[Documentation](https://en.wikipedia.org/wiki/Call_stack)**
## See Also

+ [PHP: debug_backtrace vs. debugger call stack](https://medium.com/@rob.fulwell/php-debug-backtrace-vs-debugger-call-stack-e13dbeebde71)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Stack](stack.html)
+ [Backtrace](backtrace.html)
+ [Debug](debug.html)
+ [Depth](depth.html)
