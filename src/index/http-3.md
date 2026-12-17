# HTTP/3
``HTTP/3`` is the third major version of the HTTP protocol. Unlike ``HTTP/1.1`` and ``HTTP/2``, which run over TCP, HTTP/3 runs over ``QUIC``, a transport protocol built on top of UDP.

By moving to ``QUIC``, ``HTTP/3`` removes the TCP-level head-of-line blocking that still affects ``HTTP/2``: a lost packet only stalls the stream it belongs to, not every request multiplexed on the connection. HTTP/3 also inherits ``QUIC``'s built-in TLS 1.3 encryption, 0-RTT connection resumption, and connection migration, which is a connection can survive a client switching networks. Header compression is handled by ``QPACK``, an adaptation of HTTP/2's HPACK designed to tolerate ``QUIC``'s out-of-order stream delivery.

PHP does not natively supports ``HTTP/3``; it depends on a ``QUIC``-capable extension or client library, and on the underlying TLS stack, with OpenSSL 3.5+, exposing the ``QUIC`` APIs the extension needs.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http-3.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http-3.html","name":"HTTP\/3","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Sep 2026 08:09:22 +0000","dateModified":"Thu, 17 Sep 2026 08:09:22 +0000","description":"HTTP\/3 is the third major version of the HTTP protocol","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http-3.html"]}],"alternateName":["http3"],"keywords":["protocol","web"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/quic.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/https.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/alpn.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tls.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.rfc-editor.org\/rfc\/rfc9114"},{"@type":"CreativeWork","name":"PHP speaks QUIC now, and OpenSSL did the hard part","url":"https:\/\/dev.to\/mikepultz\/php-speaks-quic-now-and-openssl-did-the-hard-part-2329"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"http-3"}]}]}</script>
**[Documentation](https://www.rfc-editor.org/rfc/rfc9114)**
## See Also

+ [PHP speaks QUIC now, and OpenSSL did the hard part](https://dev.to/mikepultz/php-speaks-quic-now-and-openssl-did-the-hard-part-2329)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [QUIC](quic.html)
+ [Hyper Text Transfer Protocol (HTTP)](http.html)
+ [Hyper Text Transfer Protocol Secure (HTTPS)](https.html)
+ [Application-Layer Protocol Negotiation (ALPN)](alpn.html)
+ [Transport Layer Security (TLS)](tls.html)
