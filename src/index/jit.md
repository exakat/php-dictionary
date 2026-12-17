# Just In Time (JIT)
Just-In-Time compilation is a technique used in computer science and programming languages to improve the runtime performance of code execution.

In traditional interpretation of programming languages like PHP, code is executed line by line by an interpreter. This can lead to some performance bottlenecks, especially for code that is executed frequently or for applications that require high throughput.

With Just-In-Time compilation, the code is not interpreted line by line. Instead, it's analyzed and compiled into machine code just before it's executed. This compiled code is then stored in memory and can be executed much more efficiently than interpreted code. This approach can significantly improve the performance of a programming language.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/jit.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/jit.html","name":"Just In Time (JIT)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Just-In-Time compilation is a technique used in computer science and programming languages to improve the runtime performance of code execution","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/jit.html"]}],"keywords":["acronym","internals","feature"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/aot.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compile.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/opcache.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/bottleneck.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/interpreted.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/monomorphization.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/ssa.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/engine.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compile-time-evaluation.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compiler.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/memory-arena.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/opcache-preloading.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/php.watch\/versions\/8.0\/JIT"},{"@type":"CreativeWork","name":"Exploring the New PHP JIT Compiler","url":"https:\/\/www.zend.com\/blog\/exploring-new-php-jit-compiler"},{"@type":"CreativeWork","name":"PHP 8.4 JIT Under the Microscope: Benchmarking Real Symfony 7.4 Applications (Part 1)","url":"https:\/\/medium.com\/@laurentmn\/%EF%B8%8F-php-8-4-jit-under-the-microscope-benchmarking-real-symfony-7-4-applications-part-1-c685e1326f5e"},{"@type":"CreativeWork","name":"How PHP generates machine code","url":"https:\/\/phpunit.expert\/articles\/how-php-generates-machine-code.html"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"jit"}]}]}</script>
**[Documentation](https://php.watch/versions/8.0/JIT)**
## See Also

+ [Exploring the New PHP JIT Compiler](https://www.zend.com/blog/exploring-new-php-jit-compiler)
+ [PHP 8.4 JIT Under the Microscope: Benchmarking Real Symfony 7.4 Applications (Part 1)](https://medium.com/@laurentmn/%EF%B8%8F-php-8-4-jit-under-the-microscope-benchmarking-real-symfony-7-4-applications-part-1-c685e1326f5e)
+ [How PHP generates machine code](https://phpunit.expert/articles/how-php-generates-machine-code.html)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Ahead Of Time](aot.html)
+ [Compile](compile.html)
+ [Opcache](opcache.html)
+ [Bottleneck](bottleneck.html)
+ [Interpreted](interpreted.html)
+ [Monomorphization](monomorphization.html)
+ [Static Single Assignment Form (SSA)](ssa.html)
+ [PHP Engine](engine.html)
+ [Compile-time Evaluation](compile-time-evaluation.html)
+ [Compiler](compiler.html)
+ [Memory Arena](memory-arena.html)
+ [OPcache Preloading](opcache-preloading.html)
