# E
The letter ``e``, or ``E``, plays several distinct roles:

+ Floating number format: ``e`` is used as part of a float literal to denote a power of 10. ``1.5e3`` means ``1.5 × 10³ = 1500``, and ``7E-10`` means ``7 × 10⁻¹⁰``. The letter is case-insensitive in this context. It is not an operator; it is part of the numeric syntax
+ Exponential constant: ``M_E`` is a PHP predefined math constant equal to Euler's number ``e ≈ 2.718281828459045``. It is the base of the natural logarithm, and satisfies ``log(M_E) === 1``. The function ``exp(1)`` also returns this value, although floating-point rounding means ``exp(1) === M_E`` may evaluate to ``false``
+ Euler constant: ``M_EULER`` is a distinct PHP constant, equal to the Euler constant ``γ ≈ 0.5772156649015329``. It is also called ``Euler``-``Mascheroni``, or gamma. It should not be confused with ``M_E``
+ Error constant prefix: all PHP error level constants start with ``E_``: ``E_ERROR``, ``E_WARNING``, ``E_NOTICE``, ``E_DEPRECATED``, ``E_ALL``, and others. They are used with ``error_reporting()`` and combined with bitwise operators
+ Escape sequence for escape character: in double-quoted strings and heredocs, ``\e`` is the escape sequence for the ESC character, ASCII 27, ``0x1B``. It is used in ANSI terminal escape codes.

<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/e.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/e.html","name":"E","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:30 +0000","dateModified":"Thu, 17 Dec 2026 11:11:30 +0000","description":"The letter e, or E, plays several distinct roles:","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/e.html"]}],"alternateName":["m_e","euler"],"keywords":["character","math","native constant"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/float.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/exponential.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/logarithm.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nan.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/inf.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/error-reporting.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/escape-sequence.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/exponent.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/language.types.float.php"},{"@type":"CreativeWork","name":"Math constants","url":"https:\/\/www.php.net\/manual\/en\/math.constants.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"e"}]}]}</script>
```php
<?php

    // e in float scientific notation
    $a = 1.5e3;   // 1500.0
    $b = 7E-10;   // 0.0000000007
    $c = 1e308;   // close to PHP_FLOAT_MAX

    // M_E : Euler's number
    echo M_E;             // 2.718281828459
    echo exp(1);          // 2.718281828459
    echo log(M_E);        // 1

    // M_EULER : Euler-Mascheroni constant (different from M_E)
    echo M_EULER;         // 0.57721566490153

    // E_ error level constants
    error_reporting(E_ALL);
    error_reporting(E_ERROR | E_WARNING);

    // \e escape sequence : ESC character for ANSI terminal codes
    echo "\e[31mRed text\e[0m\n";

?>
```

**[Documentation](https://www.php.net/manual/en/language.types.float.php)**
## See Also

+ [Math constants](https://www.php.net/manual/en/math.constants.php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Floating Point Numbers](float.html)
+ [Exponential](exponential.html)
+ [Logarithm](logarithm.html)
+ [Not A Number (NAN)](nan.html)
+ [INF](inf.html)
+ [Error Reporting](error-reporting.html)
+ [Escape Sequences](escape-sequence.html)
+ [Exponent](exponent.html)
