# Concurrency
Concurrency, sometimes misspelled ``concurency``, is a concept in computing where multiple tasks are in progress at the same time.

PHP uses several ways to handle concurrency:

+ Externally, by the webserver or PHP-fpm
+ Internally, with forked processes, with pcntl
+ Internally, with threads, with parallel
+ Cooperating, with fibers
+ Non-blocking IO, with swoole or amphp.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/concurrency.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/concurrency.html","name":"Concurrency","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Fri, 18 Sep 2026 04:45:24 +0000","dateModified":"Fri, 18 Sep 2026 04:45:24 +0000","description":"Concurrency, sometimes misspelled concurency, is a concept in computing where multiple tasks are in progress at the same time","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/concurrency.html"]}],"alternateName":["concurency"],"keywords":["parallelism"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/thread.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/process.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/asynchronous.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/fpm.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/atomic-operation.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/file_put_contents.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mutex.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/race-condition.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/actor-model.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cache-stampede.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/green-thread.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/software-transactional-memory.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/amp.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/reactphp.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sem.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/shared-memory.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/shared.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Concurrency_(computer_science)"},{"@type":"CreativeWork","name":"Understanding Concurrency in PHP","url":"https:\/\/www.honeybadger.io\/blog\/php-concurrency\/"},{"@type":"CreativeWork","name":"Understanding Fibers in PHP: A New Way to Handle Concurrency","url":"https:\/\/itsimiro.medium.com\/understanding-fibers-in-php-a-new-way-to-handle-concurrency-ed07424320ff"},{"@type":"CreativeWork","name":"PHP is 5x Faster Than NestJS? Rethinking High-Load with Swoole","url":"https:\/\/dev.to\/roman_shneer_9301c1e5f2fd\/headline-php-is-5x-faster-than-nestjs-rethinking-high-load-with-swoole-31di"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.43","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"concurrency"}]}]}</script>
**[Documentation](https://en.wikipedia.org/wiki/Concurrency_(computer_science))**
## See Also

+ [Understanding Concurrency in PHP](https://www.honeybadger.io/blog/php-concurrency/)
+ [Understanding Fibers in PHP: A New Way to Handle Concurrency](https://itsimiro.medium.com/understanding-fibers-in-php-a-new-way-to-handle-concurrency-ed07424320ff)
+ [PHP is 5x Faster Than NestJS? Rethinking High-Load with Swoole](https://dev.to/roman_shneer_9301c1e5f2fd/headline-php-is-5x-faster-than-nestjs-rethinking-high-load-with-swoole-31di)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [fibers](https://www.php.net/fibers)
+ [parallel](https://www.php.net/parallel)
+ [pcntl](https://www.php.net/pcntl)

## Related

+ [Thread](thread.html)
+ [Process](process.html)
+ [Asynchronous](asynchronous.html)
+ [FastCGI Process Manager (FPM)](fpm.html)
+ [Atomic Operation](atomic-operation.html)
+ [file\_put\_contents()](file_put_contents.html)
+ [Mutex](mutex.html)
+ [Race Condition](race-condition.html)
+ [Actor Model](actor-model.html)
+ [Cache Stampede](cache-stampede.html)
+ [Green Thread](green-thread.html)
+ [Software Transactional Memory (STM)](software-transactional-memory.html)
+ [Asynchronous Markup Protocol (AMP)](amp.html)
+ [ReactPHP](reactphp.html)
+ [Semaphore](sem.html)
+ [Shared Memory](shared-memory.html)
+ [Shared](shared.html)
