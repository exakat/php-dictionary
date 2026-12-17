# Hexagonal Architecture
Hexagonal architecture, also known as Ports and Adapters architecture or the Onion architecture, is a software architectural pattern that promotes the separation of concerns and emphasizes modularity and flexibility. It was introduced by ``Alistair Cockburn`` in 2005 as a way to address the challenges of building maintainable and testable software systems.

In hexagonal architecture, the core principle is the isolation of the application's business logic from external dependencies such as databases, frameworks, user interfaces, and external services. The architecture consists of three main components:

+ ``Core/Application Layer``: this layer represents the business logic or the application's core functionality. It encapsulates the use cases and domain models that define the behavior of the system. The core does not depend on any specific technologies or external systems.
+ ``Ports and Adapters``: this layer acts as a boundary between the application and its external dependencies. It consists of two types of components:
+ ``Ports``: these are interfaces or contracts that define the interaction between the core/application layer and the external systems. They provide a way for the core to communicate its needs and receive data or trigger actions.
+ ``Adapters``: these are the implementations of the ports, connecting the core with the external systems. Adapters translate the core's requests into a format that external systems can understand and vice versa. They handle the technical details of communication, such as data persistence, network protocols, or user interface rendering.
+ ``External Systems``: this layer includes databases, frameworks, user interfaces, messaging systems, or any other external dependencies. The core does not have direct knowledge of these systems. Instead, it communicates through the defined ports and relies on the adapters to interact with them.

The hexagonal architecture promotes loose coupling, which makes the system more maintainable, testable, and adaptable to changes. It allows for easier swapping of external dependencies or modifying user interfaces without affecting the core business logic. The separation of concerns and clear boundaries between layers also make the system easier to understand and reason about.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/hexagonal.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/hexagonal.html","name":"Hexagonal Architecture","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Sep 2026 09:02:13 +0000","dateModified":"Thu, 17 Sep 2026 09:02:13 +0000","description":"Hexagonal architecture, also known as Ports and Adapters architecture or the Onion architecture, is a software architectural pattern that promotes the separation of concerns and emphasizes modularity and flexibility","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/hexagonal.html"]}],"alternateName":["hexagonal-architecture"],"keywords":["design"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/adapter.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/onion-architecture.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/application.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/business-logic.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Hexagonal_architecture_(software)"},{"@type":"CreativeWork","name":"From Chaos to Clean: Implementing Hexagonal Architecture in PHP","url":"https:\/\/dev.to\/helmarjunior\/from-chaos-to-clean-implementing-hexagonal-architecture-in-php-2n01"},{"@type":"CreativeWork","name":"Hexagonal Architechure (Ports and Adapters) with PHP","url":"https:\/\/leosteil.medium.com\/hexagonal-architechure-ports-and-adpters-with-php-95d3fdb94656"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"hexagonal"}]}]}</script>
**[Documentation](https://en.wikipedia.org/wiki/Hexagonal_architecture_(software))**
## See Also

+ [From Chaos to Clean: Implementing Hexagonal Architecture in PHP](https://dev.to/helmarjunior/from-chaos-to-clean-implementing-hexagonal-architecture-in-php-2n01)
+ [Hexagonal Architechure (Ports and Adapters) with PHP](https://leosteil.medium.com/hexagonal-architechure-ports-and-adpters-with-php-95d3fdb94656)

## Composer packages

+ [pccomponentes/ddd](https://packagist.org/packages/pccomponentes/ddd)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Adapters](adapter.html)
+ [Onion Architecture](onion-architecture.html)
+ [Application](application.html)
+ [Business Logic](business-logic.html)

## Related packages

+ [pccomponentes/ddd](https://packagist.org/packages/pccomponentes/ddd)
