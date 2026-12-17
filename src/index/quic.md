# QUIC
``QUIC`` is a transport protocol that runs over UDP instead of TCP. It was originally designed at Google and later standardized by the IETF; it is the transport that powers HTTP/3.

QUIC bundles together several things that used to be separate layers: it multiplexes multiple independent streams over a single connection, so a lost packet on one stream no longer blocks the others, unlike HTTP/2 over TCP, which suffers from head-of-line blocking. It also folds the TLS 1.3 handshake into the connection setup, supports 0-RTT resumption for returning clients, and allows a connection to survive the client changing IP address or network, aka connection migration, since connections are identified by a connection ID rather than by the traditional IP/port tuple.

Because QUIC re-implements reliability, congestion control, and loss recovery in userspace instead of relying on the kernel's TCP stack, most implementations, like ``ngtcp2`` or ``quiche``, are separate libraries rather than an OS-level socket type. PHP does not support QUIC natively; support requires a dedicated extension, typically built with FFI or a C extension binding to one of those libraries, and depends on OpenSSL 3.5+ for the QUIC-aware TLS APIs.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/quic.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/quic.html","name":"QUIC","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"QUIC is a transport protocol that runs over UDP instead of TCP","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/quic.html"]}],"keywords":["protocol"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/udp.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tls.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http-3.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/alpn.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/openssl.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/ffi.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php-extension.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.rfc-editor.org\/rfc\/rfc9000"},{"@type":"CreativeWork","name":"PHP speaks QUIC now, and OpenSSL did the hard part","url":"https:\/\/dev.to\/mikepultz\/php-speaks-quic-now-and-openssl-did-the-hard-part-2329"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"quic"}]}]}</script>
**[Documentation](https://www.rfc-editor.org/rfc/rfc9000)**
## See Also

+ [PHP speaks QUIC now, and OpenSSL did the hard part](https://dev.to/mikepultz/php-speaks-quic-now-and-openssl-did-the-hard-part-2329)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [User Datagram Protocol (UDP)](udp.html)
+ [Transport Layer Security (TLS)](tls.html)
+ [HTTP/3](http-3.html)
+ [Application-Layer Protocol Negotiation (ALPN)](alpn.html)
+ [OpenSSL](openssl.html)
+ [Foreign Function Interface (FFI)](ffi.html)
+ [PHP Extensions](php-extension.html)
