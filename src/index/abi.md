# ABI (Application Binary Interface)
An ABI, or application binary interface, is the low-level contract between compiled pieces of code. It defines calling conventions, data layout and struct sizes, exported symbol names, and how values are passed between a caller and a callee. Code compiled against one ABI cannot be loaded safely against another.

For PHP extensions, the ABI depends on the PHP version, the build, such as thread-safe ZTS or non-thread-safe NTS, debug or release, and the platform. A compiled extension, such as one installed through PIE, must match the PHP build it loads into, or PHP will refuse to load it or crash.

An API, by contrast, is the source-level contract. Source code can keep compiling against an unchanged API while the ABI breaks, which is why extensions are rebuilt for each PHP version.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/abi.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/abi.html","name":"ABI (Application Binary Interface)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:30 +0000","dateModified":"Thu, 17 Dec 2026 11:11:30 +0000","description":"An ABI, or application binary interface, is the low-level contract between compiled pieces of code","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/abi.html"]}],"alternateName":["application-binary-interface"],"keywords":["architecture","build","acronym"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/zts.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nts.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/extension.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pie.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Application_binary_interface"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"abi"}]}]}</script>
**[Documentation](https://en.wikipedia.org/wiki/Application_binary_interface)**
## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [ZTS (Zend Thread Safety)](zts.html)
+ [NTS (Non-Thread-Safe)](nts.html)
+ [Extensions](extension.html)
+ [PHP Installer For Extensions (PIE)](pie.html)
