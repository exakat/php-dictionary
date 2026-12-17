# Egress Filtering
Egress filtering, or egress control, is the practice of monitoring and restricting outbound network traffic leaving a server or network, as opposed to ingress filtering, which controls incoming traffic.

Rules are typically enforced at the firewall, proxy or cloud security group level, allowing outbound connections only to known destinations, ports and protocols, and blocking or logging everything else.

For a PHP application, egress filtering is a defense-in-depth measure against Server-Side Request Forgery: even if an attacker manages to make the application issue an outbound request to an internal service or a malicious host, a properly configured egress rule can block the connection before it reaches its target.

Egress filtering also limits the damage of a successful compromise, by preventing a hijacked process from exfiltrating data or reaching a command-and-control server.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/egress-filtering.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/egress-filtering.html","name":"Egress Filtering","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Sun, 30 Aug 2026 10:14:05 +0000","dateModified":"Sun, 30 Aug 2026 10:14:05 +0000","description":"Egress filtering, or egress control, is the practice of monitoring and restricting outbound network traffic leaving a server or network, as opposed to ingress filtering, which controls incoming traffic","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/egress-filtering.html"]}],"alternateName":["egress-control"],"keywords":["security","network","concept"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/ssrf.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/security.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/firewall.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/network.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/curl.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.twingate.com\/blog\/glossary\/egress-filtering"},{"@type":"CreativeWork","name":"Ingress & Egress Filtering","url":"https:\/\/www.ncsc.gov.ie\/emailsfrom\/reports\/ddos\/ddos-resources\/ingress-egress\/"},{"@type":"CreativeWork","name":"Egress Filtering 101: What it is and how to do it","url":"https:\/\/www.calyptix.com\/educational-resources\/egress-filtering-101-what-it-is-and-how-to-do-it\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"egress-filtering"}]}]}</script>
**[Documentation](https://www.twingate.com/blog/glossary/egress-filtering)**
## See Also

+ [Ingress & Egress Filtering](https://www.ncsc.gov.ie/emailsfrom/reports/ddos/ddos-resources/ingress-egress/)
+ [Egress Filtering 101: What it is and how to do it](https://www.calyptix.com/educational-resources/egress-filtering-101-what-it-is-and-how-to-do-it/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Server-Side Request Forgery (SSRF)](ssrf.html)
+ [Security](security.html)
+ [Firewall](firewall.html)
+ [Network](network.html)
+ [Client URL (CURL)](curl.html)
