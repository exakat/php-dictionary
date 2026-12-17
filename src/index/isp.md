# Interface Segregation Principle (ISP)
The interface segregation principle, or ISP, states that no code should be forced to depend on methods it does not use. It is the ``I`` in the SOLID principles of object-oriented design, and it recommends splitting large, general-purpose interfaces into smaller, more specific ones, so that implementing classes only need to know about the methods that are actually relevant to them. Violating ISP typically shows up as ``fat`` interfaces, where implementers are forced to provide empty or throwing stubs for methods they don't need, which increases coupling and makes the codebase harder to maintain and extend.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/isp.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/isp.html","name":"Interface Segregation Principle (ISP)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 10 Nov 2026 11:31:16 +0000","dateModified":"Tue, 10 Nov 2026 11:31:16 +0000","description":"The interface segregation principle, or ISP, states that no code should be forced to depend on methods it does not use","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/isp.html"]}],"keywords":["solid","acronym"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/solid.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Interface_segregation_principle"},{"@type":"CreativeWork","name":"SOLID Design Principles Explained: Interface Segregation with Code Examples","url":"https:\/\/stackify.com\/interface-segregation-principle\/"},{"@type":"CreativeWork","name":"How To Use Interface Segregation Principle in PHP\/Laravel","url":"https:\/\/mohasin-dev.medium.com\/how-to-use-interface-segregation-principle-in-php-laravel-e5442d847da3"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"isp"}]}]}</script>
**[Documentation](https://en.wikipedia.org/wiki/Interface_segregation_principle)**
## See Also

+ [SOLID Design Principles Explained: Interface Segregation with Code Examples](https://stackify.com/interface-segregation-principle/)
+ [How To Use Interface Segregation Principle in PHP/Laravel](https://mohasin-dev.medium.com/how-to-use-interface-segregation-principle-in-php-laravel-e5442d847da3)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [SOLID](solid.html)
