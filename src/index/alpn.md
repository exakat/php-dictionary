# Application-Layer Protocol Negotiation (ALPN)
``ALPN`` is a TLS extension that lets a client and server agree on which application protocol to use over an encrypted connection, as part of the TLS handshake itself, rather than after the connection is already open.

During the handshake, the client sends a list of protocols it supports, such as ``h3`` for HTTP/3, ``h2`` for HTTP/2, or ``http/1.1``, and the server picks one and confirms it before the connection finishes negotiating. This avoids the extra round trip that protocol detection would otherwise cost, and is how browsers and servers agree to speak HTTP/2 or HTTP/3 without first trying and falling back.

``ALPN`` negotiation is handled by the TLS layer, via OpenSSL, underneath stream contexts or a ``QUIC``-capable extension; it is not something userland code negotiates directly, though stream context options can be used to restrict or inspect the negotiated protocol.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/alpn.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/alpn.html","name":"Application-Layer Protocol Negotiation (ALPN)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 17:28:21 +0000","dateModified":"Thu, 17 Dec 2026 17:28:21 +0000","description":"ALPN is a TLS extension that lets a client and server agree on which application protocol to use over an encrypted connection, as part of the TLS handshake itself, rather than after the connection is already open","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/alpn.html"]}],"keywords":["acronym","protocol"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tls.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/quic.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http-3.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/https.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/openssl.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.rfc-editor.org\/rfc\/rfc7301"},{"@type":"CreativeWork","name":"PHP speaks QUIC now, and OpenSSL did the hard part","url":"https:\/\/dev.to\/mikepultz\/php-speaks-quic-now-and-openssl-did-the-hard-part-2329"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"alpn"}]}]}</script>
**[Documentation](https://www.rfc-editor.org/rfc/rfc7301)**
## See Also

+ [PHP speaks QUIC now, and OpenSSL did the hard part](https://dev.to/mikepultz/php-speaks-quic-now-and-openssl-did-the-hard-part-2329)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Transport Layer Security (TLS)](tls.html)
+ [QUIC](quic.html)
+ [HTTP/3](http-3.html)
+ [Hyper Text Transfer Protocol Secure (HTTPS)](https.html)
+ [OpenSSL](openssl.html)
