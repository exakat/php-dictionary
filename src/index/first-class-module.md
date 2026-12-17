# First-Class Module
A module can itself be treated as an ordinary value, in ``OCaml`` and a few other ML-family languages. The module is passed as a function argument, returned from a function, stored in a data structure, or chosen at runtime among several implementations of the same module signature, using a construct such as ``(module M : SIG)``. This lets an entire package of types and functions be selected or swapped dynamically, the way an object implementing an interface would be in an object-oriented language, but at the granularity of a whole module rather than a single instance.

This differs from ordinary module systems, where a module is only a static, compile-time unit of organization: something that ``import`` by name, but never hold, pass around, or compute with as a value.

PHP has no module construct at all, first-class or otherwise; a namespace is a compile-time naming device with no runtime representation and cannot be assigned to a variable, passed as an argument, or chosen dynamically. The closest PHP comes to swapping an entire package of related functionality at runtime is choosing between classes, typically through dependency injection or a factory that returns different objects implementing the same interface.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/first-class-module.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/first-class-module.html","name":"First-Class Module","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Fri, 18 Sep 2026 09:31:56 +0000","dateModified":"Fri, 18 Sep 2026 09:31:56 +0000","description":"A module can itself be treated as an ordinary value, in OCaml and a few other ML-family languages","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/first-class-module.html"]}],"keywords":["concept","not supported"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/module-system.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/namespace.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/interface.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dependency-injection.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/v2.ocaml.org\/manual\/firstclassmodules.html"},{"@type":"CreativeWork","name":"Namespaces","url":"https:\/\/www.php.net\/manual\/en\/language.namespaces.php"},{"@type":"CreativeWork","name":"Object Interfaces","url":"https:\/\/www.php.net\/manual\/en\/language.oop5.interfaces.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"first-class-module"}]}]}</script>
**[Documentation](https://v2.ocaml.org/manual/firstclassmodules.html)**
## See Also

+ [Namespaces](https://www.php.net/manual/en/language.namespaces.php)
+ [Object Interfaces](https://www.php.net/manual/en/language.oop5.interfaces.php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Module System with Explicit Exports](module-system.html)
+ [Namespaces](namespace.html)
+ [Interface](interface.html)
+ [Dependency Injection](dependency-injection.html)
