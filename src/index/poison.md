# Poisoning
Poisoning is an attack, or a failure, where bad data is inserted into a system that trusts its inputs, so that later users or processes consume the corrupted result. The corruption spreads because the system stores or reuses the bad value instead of rejecting it.

Common forms:

+ **DNS poisoning (cache poisoning)**: a forged DNS answer is accepted by a resolver, which then serves the wrong IP address for a domain to every client that asks for it until the entry expires.
+ **Web cache poisoning**: an attacker gets a cache (CDN, reverse proxy) to store a malicious or manipulated response, such as through an unkeyed header, and serve it to other visitors.
+ **Data poisoning**: training or input data is altered so that a model, a statistic or a dataset produces wrong results.
+ **Object or session poisoning**: an untrusted value is written into a session, a cache key or a serialized object, and later code uses it as if it were trusted.

Defences include validating inputs before storing them, keying caches on every input that changes the response, signing or authenticating data sources, and using DNSSEC for DNS answers.

Poisoning differs from a plain bug: the bad value is stored and reused, which spreads the damage beyond the request that introduced it.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/poison.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/poison.html","name":"Poisoning","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"Poisoning is an attack, or a failure, where bad data is inserted into a system that trusts its inputs, so that later users or processes consume the corrupted result","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/poison.html"]}],"alternateName":["poisoning","cache-poisoning","data-poisoning"],"keywords":["security"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dns.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/injection.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/object-injection.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cache.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.cloudflare.com\/learning\/dns\/dns-cache-poisoning\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"poison"}]}]}</script>
**[Documentation](https://www.cloudflare.com/learning/dns/dns-cache-poisoning/)**
## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Domain Name System (DNS)](dns.html)
+ [Injection](injection.html)
+ [Object Injection](object-injection.html)
+ [Cache](cache.html)
