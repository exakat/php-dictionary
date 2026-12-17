# Local-First
Local-first is a software design where the user's device holds the primary copy of the data and the application works on it directly, with no server round-trip needed for reads and writes. A server is used to sync changes between devices when it is available, rather than being the single source of truth. The application keeps working offline, and edits made on several devices are merged afterwards.

Key properties:

+ Reads and writes hit local storage first, so the interface responds without waiting for the network.
+ The data stays usable offline and survives a server outage.
+ Changes made on different devices are merged by a sync engine. Conflict-free replicated data types, called CRDT, or explicit conflict rules handle the cases where two devices edit the same record.
+ The user keeps more control over their data, since a copy lives on their own device.

In a PHP project, the server side is usually a sync endpoint that stores and relays changes between devices, while the local store lives in the browser or in a desktop app. PHP does not run on the device itself, so a PHP-only stack cannot be local-first on its own.

Contrast with a server-first, or cloud-first, design, where the server holds the source of truth and the client is a thin view that needs a connection to work.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/local-first.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/local-first.html","name":"Local-First","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 17:02:27 +0000","dateModified":"Thu, 17 Dec 2026 17:02:27 +0000","description":"Local-first is a software design where the user's device holds the primary copy of the data and the application works on it directly, with no server round-trip needed for reads and writes","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/local-first.html"]}],"alternateName":["local-first-software","offline-first","cloud-first","server-first"],"keywords":["architecture","sync"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/architecture.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.inkandswitch.com\/essay\/local-first\/"},{"@type":"CreativeWork","name":"Local-first software: You own your data, in spite of the cloud","url":"https:\/\/www.inkandswitch.com\/essay\/local-first\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"local-first"}]}]}</script>
**[Documentation](https://www.inkandswitch.com/essay/local-first/)**
## See Also

+ [Local-first software: You own your data, in spite of the cloud](https://www.inkandswitch.com/essay/local-first/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Architecture](architecture.html)
