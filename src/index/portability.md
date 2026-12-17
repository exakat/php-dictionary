# Portability
Portability refers to the ability of a PHP codebase to run on different platforms or environments without requiring significant modifications. It means that the code can be easily transferred from one system to another, such as different operating systems or web servers, without encountering compatibility issues or breaking functionality.

The notion of portability is essential because PHP applications are often deployed on various platforms, like Windows, Linux, or macOS, and different web servers like Apache HTTP Server or Nginx. 

To ensure portability of PHP code, developers should follow best practices such as avoiding platform-specific functions, libraries, or configurations. Additionally, frameworks and libraries promote portability, such as Laravel or Symfony.

For example, some PHP functions are not available on Windows or Linux; some extensions are not available on all platforms, such as ``scoutapm`` or ``com``. Such non-portable features should not be used, or made optional in code for which portability is important. For example, the COM extension, or the ``win32service`` extension, is available only on Windows; the extensions ``ev`` and ``eio`` are only available on Linux. When accessing files, both the / used by Linux, and \ used by Windows are supported, though it is recommended to use the ``/``.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/portability.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/portability.html","name":"Portability","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"Portability refers to the ability of a PHP codebase to run on different platforms or environments without requiring significant modifications","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/portability.html"]}],"keywords":["system"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/slash.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/directory_separator.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Software_portability"},{"@type":"CreativeWork","name":"Writing Portable Code for Windows and Unix","url":"https:\/\/www.oreilly.com\/library\/view\/programming-php-3rd\/9781449361068\/ch14s01.html"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.43","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"portability"}]}]}</script>
**[Documentation](https://en.wikipedia.org/wiki/Software_portability)**
## See Also

+ [Writing Portable Code for Windows and Unix](https://www.oreilly.com/library/view/programming-php-3rd/9781449361068/ch14s01.html)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [osmanov/pecl-eio](https://packagist.org/packages/osmanov/pecl-eio)

## Related

+ [Slash /](slash.html)
+ [DIRECTORY\_SEPARATOR](directory_separator.html)
