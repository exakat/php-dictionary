# Shared Memory Operations (SHMOP)
``shmop`` is a PHP extension that gives direct, low-level access to Unix shared memory segments. It exposes a small set of functions, ``shmop_open()``, ``shmop_read()``, ``shmop_write()``, ``shmop_size()``, and ``shmop_delete()``, to allocate a block of shared memory, read from it, write to it, and release it.

Because the memory segment is identified by a system id and lives outside the memory of any single PHP process, it can be opened and shared by multiple, otherwise unrelated processes: several PHP-FPM workers, or a mix of PHP and non-PHP processes, can all attach to the same segment and see each other's writes immediately, without going through a database, a file, or a network round-trip.

``shmop`` provides no built-in locking or synchronization, so concurrent writers must coordinate themselves, typically using the ``sysvsem`` semaphore functions, to avoid corrupting the segment with interleaved writes.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/shmop.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/shmop.html","name":"Shared Memory Operations (SHMOP)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Sat, 11 Jul 2026 09:32:12 +0000","dateModified":"Sat, 11 Jul 2026 09:32:12 +0000","description":"shmop is a PHP extension that gives direct, low-level access to Unix shared memory segments","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/shmop.html"]}],"keywords":["extension","acronym"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/shared-memory.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/shared.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sem.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/concurrency.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/book.shmop.php"},{"@type":"CreativeWork","name":"shmop basic examples","url":"https:\/\/www.php.net\/manual\/en\/shmop.examples-basic.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"shmop"}]}]}</script>
```php
<?php

    // adapted from the PHP manual: https://www.php.net/manual/en/shmop.examples-basic.php
    $shm_id = shmop_open(0xff3, 'c', 0644, 100);

    $data = 'shared payload';
    shmop_write($shm_id, $data, 0);

    $read = shmop_read($shm_id, 0, strlen($data));
    echo $read . PHP_EOL;

    shmop_delete($shm_id);

?>
```

**[Documentation](https://www.php.net/manual/en/book.shmop.php)**
## See Also

+ [shmop basic examples](https://www.php.net/manual/en/shmop.examples-basic.php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [shmop](https://www.php.net/shmop)

## Related

+ [Shared Memory](shared-memory.html)
+ [Shared](shared.html)
+ [Semaphore](sem.html)
+ [Concurrency](concurrency.html)
