# Type Checking
Type checking is the process of verifying that the types of expressions, variables, arguments, and return values are consistent with their declarations and usage. It can take place before execution, as static type checking, or during execution, as runtime type checking, and the two complement each other.

Static type checking is performed by tools before the script ever runs. These tools rely on type inference to deduce the type of every expression, then compare those inferred types against declared signatures and usage. Because PHP does not natively support generics, static checkers extend the language with PHPDoc-style ``@template`` annotations that let a single class or function describe type-safe behaviour for multiple element types; those annotations exist only for the checker and are fully erased at runtime.

Runtime type checking is enforced by the PHP engine at the moment a typed boundary is crossed: when a function is called, when a value is assigned to a typed property, or when a function returns. In strict mode, ``declare(strict_types=1)``, PHP rejects values that do not match the declared type instead of coercing them, throwing a ``TypeError``. Explicit guards such as ``is_string()``, ``instanceof``, or ``assert()`` are also runtime checks that programmers add themselves.

The two phases sit at different points in the order of execution: static analysis happens entirely before the script starts, while runtime enforcement happens progressively as each statement executes. A type error caught statically prevents a whole class of bugs from ever reaching production; a runtime error caught by PHP's engine surfaces only when the relevant code path is actually reached.

<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-checking.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-checking.html","name":"Type Checking","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 01 Sep 2026 05:31:03 +0000","dateModified":"Tue, 01 Sep 2026 05:31:03 +0000","description":"Type checking is the process of verifying that the types of expressions, variables, arguments, and return values are consistent with their declarations and usage","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-checking.html"]}],"alternateName":["type-verification"],"keywords":["type","concept","quality","rfc","static analysis"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-inference.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sca.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/runtime-checks.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/gradual-type-checking.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/generics.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-erasure.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/order-of-execution.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/strict_types.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/typeerror.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-juggling.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-coverage.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/instanceof.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/is_a.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/array-shape.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nominal-type.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/phantom-type.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/refinement-type.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/strict.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/structural-typing.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/type-narrowing.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/coercion.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/gettype.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/is_array.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/is_bool.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/is_int.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/is_iterable.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/is_string.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/gradual-typing.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/is_float.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/phpstan.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/psalm.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Type_system#Type_checking"},{"@type":"CreativeWork","name":"PHP RFC: Scalar Type Declarations","url":"https:\/\/wiki.php.net\/rfc\/scalar_type_hints_v5"},{"@type":"CreativeWork","name":"PHPStan \u2013 Understanding Types","url":"https:\/\/phpstan.org\/writing-php-code\/phpdoc-types"},{"@type":"CreativeWork","name":"Psalm \u2013 Typing in Psalm","url":"https:\/\/psalm.dev\/docs\/annotating_code\/type_syntax\/atomic_types\/"},{"@type":"CreativeWork","name":"Runtime type checking is great","url":"https:\/\/blog.jez.io\/runtime-type-checking\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"type-checking"}]}]}</script>
```php
<?php

    declare(strict_types=1);

    // Static type checking that verifies this signature is used correctly
    // Runtime type checking: PHP rejects a non-string argument at call time
    function shout(string $message): string {
        return strtoupper($message);
    }

    // PHPDoc generics: @template T informs static checkers; erased at runtime
    /**
     * @template T
     * @param T $value
     * @return T
     */
    function identity(mixed $value): mixed {
        return $value;
    }

    // Explicit runtime check narrows the type for both static and runtime phases
    function process(mixed $value): string {
        if (!is_string($value)) {
            throw new \TypeError('Expected string');
        }
        // inferred as string from here by static checkers AND enforced at runtime
        return strtoupper($value);
    }

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Type_system#Type_checking)**
## See Also

+ [PHP RFC: Scalar Type Declarations](https://wiki.php.net/rfc/scalar_type_hints_v5)
+ [PHPStan – Understanding Types](https://phpstan.org/writing-php-code/phpdoc-types)
+ [Psalm – Typing in Psalm](https://psalm.dev/docs/annotating_code/type_syntax/atomic_types/)
+ [Runtime type checking is great](https://blog.jez.io/runtime-type-checking/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Type Inference](type-inference.html)
+ [Static Code Analysis (SCA)](sca.html)
+ [Runtime Checks](runtime-checks.html)
+ [Gradual Type Checking](gradual-type-checking.html)
+ [Generics](generics.html)
+ [Types Erasure](type-erasure.html)
+ [Order Of Execution](order-of-execution.html)
+ [strict\_types](strict_types.html)
+ [Type System](type.html)
+ [TypeError](typeerror.html)
+ [Type Juggling](type-juggling.html)
+ [Type Coverage](type-coverage.html)
+ [instanceof](instanceof.html)
+ [is\_a()](is_a.html)
+ [Array Shape](array-shape.html)
+ [Nominal Type](nominal-type.html)
+ [Phantom Type](phantom-type.html)
+ [Refinement Type](refinement-type.html)
+ [Strict](strict.html)
+ [Structural Typing](structural-typing.html)
+ [Type Narrowing](type-narrowing.html)
+ [Type Coercion](coercion.html)
+ [gettype()](gettype.html)
+ [is\_array()](is_array.html)
+ [is\_bool()](is_bool.html)
+ [is\_int()](is_int.html)
+ [is\_iterable()](is_iterable.html)
+ [is\_string()](is_string.html)
+ [Gradual Typing](gradual-typing.html)
+ [is\_float()](is_float.html)
+ [PHPStan](phpstan.html)
+ [Psalm](psalm.html)
