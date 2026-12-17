# scandir()
``scandir()`` is a native PHP function that returns an array of the names of the files and directories inside a given directory. The result includes the special entries ``.`` and ``..``, and it is sorted alphabetically in ascending order by default.

It returns ``false`` and emits a warning if the directory cannot be read.

The optional second argument changes the order: ``SCANDIR_SORT_ASCENDING``, ``SCANDIR_SORT_DESCENDING`` or ``SCANDIR_SORT_NONE``, which skips sorting and is faster.

Because it loads every entry into memory at once, it suits small or medium directories. For very large directories, read entries one at a time with ``opendir()`` and ``readdir()``.

It only lists names in one directory; it does not recurse into subdirectories. ``glob()`` filters names by a pattern instead of listing all of them.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/scandir.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/scandir.html","name":"scandir()","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"scandir() is a native PHP function that returns an array of the names of the files and directories inside a given directory","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/scandir.html"]}],"keywords":["filesystem"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/glob.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/filesystem.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/function.scandir.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"scandir"}]}]}</script>
```php
<?php

    $files = scandir('/var/log');          // sorted ascending, includes '.' and '..'
    $files = array_diff($files, ['.', '..']);  // remove the special entries

    $newest_first = scandir('/var/log', SCANDIR_SORT_DESCENDING);

```

**[Documentation](https://www.php.net/manual/en/function.scandir.php)**
## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [glob()](glob.html)
+ [File System](filesystem.html)
