# Payload
A payload is the data carried by a request or response. The payload is distinct from its envelope headers, routing information, and metadata. In an HTTP context, the payload is the body of the message: a JSON object, an XML document, form data, or a binary stream.

The term is also used outside HTTP: a queue message has a payload, a ``JWT`` has a payload, and a webhook notification carries a payload describing the event.

The request payload is typically read from ``php://input`` for raw bodies, or accessed through framework helpers that parse and validate it.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/payload.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/payload.html","name":"Payload","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Mon, 07 Sep 2026 09:29:18 +0000","dateModified":"Mon, 07 Sep 2026 09:29:18 +0000","description":"A payload is the data carried by a request or response","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/payload.html"]}],"keywords":["concept","web"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http-header.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/json.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/webhook.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/jwt.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/response.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php-input.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/request.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Payload_(computing)"},{"@type":"CreativeWork","name":"What Is a Request Payload?","url":"https:\/\/www.abstractapi.com\/guides\/api-glossary\/request-payload"},{"@type":"CreativeWork","name":"Payload header | MDN Glossary","url":"https:\/\/developer.mozilla.org\/en-US\/docs\/Glossary\/Payload_header"},{"@type":"CreativeWork","name":"Modelina","url":"https:\/\/modelina.org\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"payload"}]}]}</script>
```php
<?php

    $payload = json_decode(file_get_contents('php://input'), true);

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Payload_(computing))**
## See Also

+ [What Is a Request Payload?](https://www.abstractapi.com/guides/api-glossary/request-payload)
+ [Payload header | MDN Glossary](https://developer.mozilla.org/en-US/docs/Glossary/Payload_header)
+ [Modelina](https://modelina.org/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Hyper Text Transfer Protocol (HTTP)](http.html)
+ [HTTP Headers](http-header.html)
+ [JavaScript Object Notation (JSON)](json.html)
+ [Webhook](webhook.html)
+ [JSON Web Token (JWT)](jwt.html)
+ [Response](response.html)
+ [php://input](php-input.html)
+ [Request](request.html)
