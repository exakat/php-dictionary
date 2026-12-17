# Cohesion
Cohesion measures how closely related and focused the responsibilities of a single module, class, or function are. High cohesion means that a unit has a single, well-defined purpose and all its parts work toward that purpose. Low cohesion means it handles many unrelated concerns.

High cohesion is a desirable property: it makes code easier to understand, test, maintain, and reuse. It is the ``C`` in the SOLID principle of Single Responsibility, or SRP, and is the counterpart of low coupling.

``Robert C. Martin``'s common forms of cohesion, from weakest to strongest:

+ Coincidental: parts are grouped arbitrarily, worst case
+ Logical: parts perform similar operations, e.g., a utility class
+ Temporal: parts are executed at the same time
+ Procedural: parts follow a sequence of steps
+ Communicational: parts operate on the same data
+ Sequential: output of one part is input to the next
+ Functional: all parts contribute to a single well-defined task, best case

Architects aim for high cohesion and low coupling.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cohesion.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cohesion.html","name":"Cohesion","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:30 +0000","dateModified":"Thu, 17 Dec 2026 11:11:30 +0000","description":"Cohesion measures how closely related and focused the responsibilities of a single module, class, or function are","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cohesion.html"]}],"alternateName":["high-cohesion"],"keywords":["concept","architecture"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/coupling.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/decoupling.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/srp.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/solid.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/separation-of-concerns.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/god-object.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tech-silo.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Cohesion_(computer_science)"},{"@type":"CreativeWork","name":"PHP and Microservices: Balancing Cohesion and Coupling","url":"https:\/\/php-include.com\/php-and-microservices-balancing-cohesion-and-coupling\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"cohesion"}]}]}</script>
```php
<?php

    // Low cohesion: the class does too many unrelated things
    class Utilities {
        public function sendEmail(string $to, string $body): void { /* ... */ }
        public function calculateTax(float $price): float { return $price * 0.2; }
        public function parseDate(string $date): DateTime { return new DateTime($date); }
    }
    
    // High cohesion: each class has one focused responsibility
    class Mailer {
        public function send(string $to, string $body): void { /* ... */ }
    }
    
    class TaxCalculator {
        public function calculate(float $price): float { return $price * 0.2; }
    }

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Cohesion_(computer_science))**
## See Also

+ [PHP and Microservices: Balancing Cohesion and Coupling](https://php-include.com/php-and-microservices-balancing-cohesion-and-coupling/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Coupling](coupling.html)
+ [Decoupling](decoupling.html)
+ [Single Responsability Principle (SRP)](srp.html)
+ [SOLID](solid.html)
+ [Separation Of Concerns](separation-of-concerns.html)
+ [God Object](god-object.html)
+ [Tech Silo](tech-silo.html)
