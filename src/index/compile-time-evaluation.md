# Compile-time Evaluation
Compile-time evaluation is the ability of a compiler to execute expressions or functions during compilation, embedding the computed result directly in the compiled output rather than deferring it to runtime. C++ ``constexpr`` in C++11+ allows functions and variables to be evaluated at compile time when their inputs are compile-time constants. ``Zig``'s ``comptime`` keyword forces evaluation at compile time. Rust evaluates ``const fn`` calls in constant contexts. D calls the equivalent feature ``CTFE``: ``Compile-Time Function Evaluation``. In all cases, the intent is to move computation earlier, eliminating runtime overhead and enabling richer static guarantees.

PHP is an interpreted language. PHP source code is compiled to opcodes on every request, or cached by ``opcache``, but there is no ahead-of-time compilation phase that evaluates user-defined functions. PHP does perform limited compile-time optimisations:

+ Constant folding: simple arithmetic and string concatenation on literal values, like ``60 * 60``, ``'foo' . 'bar'`` is folded to a single value by the parser/optimiser before the opcode is emitted.
+ ``const`` declarations: scalar constant values are resolved at compile time. Constant expressions composed of other constants ``A * B`` are also folded.
+ ``Opcache``: caches the compiled opcode representation, avoiding repeated parsing, but does not evaluate user functions at cache time.
+ JIT, PHP 8.0+: the Just-In-Time compiler can optimise hot paths at runtime, but this is runtime specialisation, not compile-time evaluation.

No PHP mechanism allows a user-defined function to be annotated as evaluable at compile time, and no result of such evaluation can be used as a class constant, a default parameter value, or an attribute argument.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compile-time-evaluation.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compile-time-evaluation.html","name":"Compile-time Evaluation","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Fri, 18 Sep 2026 15:28:45 +0000","dateModified":"Fri, 18 Sep 2026 15:28:45 +0000","description":"Compile-time evaluation is the ability of a compiler to execute expressions or functions during compilation, embedding the computed result directly in the compiled output rather than deferring it to runtime","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compile-time-evaluation.html"]}],"alternateName":["constexpr","ctfe"],"keywords":["not supported","optimisation"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/const.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/constant.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/opcache.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/jit.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/template-metaprogramming.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/metaprogramming.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/constant-expression.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/enum.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compiler-optimized-function.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Compile-time_function_execution"},{"@type":"CreativeWork","name":"C++ constexpr","url":"https:\/\/en.cppreference.com\/w\/cpp\/language\/constexpr"},{"@type":"CreativeWork","name":"Zig comptime","url":"https:\/\/ziglang.org\/documentation\/master\/#comptime"},{"@type":"CreativeWork","name":"PHP OPcache","url":"https:\/\/www.php.net\/manual\/en\/book.opcache.php"},{"@type":"CreativeWork","name":"PHP JIT","url":"https:\/\/www.php.net\/manual\/en\/opcache.configuration.php#ini.opcache.jit"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"compile-time-evaluation"}]}]}</script>
```php
<?php

    // PHP folds constant arithmetic expressions at compile time (parser level).
    const SECONDS_PER_MINUTE = 60;
    const SECONDS_PER_HOUR   = SECONDS_PER_MINUTE * 60;   // folded to 3600
    const SECONDS_PER_DAY    = SECONDS_PER_HOUR   * 24;   // folded to 86400

    // Enum backed values are constant expressions: also folded.
    enum Permission: int {
        case Read    = 1 << 0;   // 1
        case Write   = 1 << 1;   // 2
        case Execute = 1 << 2;   // 4
    }

    // The following is NOT possible in PHP: functions cannot be constexpr:
    //
    //   constexpr function factorial(int $n): int {
    //       return $n <= 1 ? 1 : $n * factorial($n - 1);
    //   }
    //   const FACT_10 = factorial(10); // evaluated at compile time
    //
    // In PHP, factorial(10) is always evaluated at runtime.
    function factorial(int $n): int {
        return $n <= 1 ? 1 : $n * factorial($n - 1);
    }

    echo factorial(10); // computed at runtime every call

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Compile-time_function_execution)**
## See Also

+ [C++ constexpr](https://en.cppreference.com/w/cpp/language/constexpr)
+ [Zig comptime](https://ziglang.org/documentation/master/#comptime)
+ [PHP OPcache](https://www.php.net/manual/en/book.opcache.php)
+ [PHP JIT](https://www.php.net/manual/en/opcache.configuration.php#ini.opcache.jit)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Const](const.html)
+ [Constants](constant.html)
+ [Opcache](opcache.html)
+ [Just In Time (JIT)](jit.html)
+ [Template Metaprogramming (TMP)](template-metaprogramming.html)
+ [Metaprogramming](metaprogramming.html)
+ [Constant Expression](constant-expression.html)
+ [Enumeration (enum)](enum.html)
+ [Compiler Optimized Function](compiler-optimized-function.html)
