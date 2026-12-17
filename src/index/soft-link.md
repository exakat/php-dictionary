# Soft Link
A soft link, also called a symbolic link or symlink, is a filesystem entry that holds a path to another file or directory rather than the data itself. In PHP it is created with symlink(target, link) and read with readlink(). If the target is moved, renamed or removed, the link is left pointing at nothing, a dangling link.

Key points:

+ Can point across filesystems and to directories.
+ Breaks when its target moves or is deleted; file_exists() returns false on a dangling link.
+ Contrast with a hard link, created with link(), which points to the same file data and keeps working after the original name is removed. A hard link cannot cross filesystems or point to a directory.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-link.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-link.html","name":"Soft Link","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"A soft link, also called a symbolic link or symlink, is a filesystem entry that holds a path to another file or directory rather than the data itself","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-link.html"]}],"alternateName":["symlink","symbolic-link"],"keywords":["filesystem","soft"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/filesystem.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/soft-delete.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/function.symlink.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"soft-link"}]}]}</script>
```php
<?php

    symlink('/srv/app/releases/42', '/srv/app/current');  // soft link
    echo readlink('/srv/app/current');                    // /srv/app/releases/42

    link('/srv/app/file.txt', '/srv/app/file-hard.txt');  // hard link

```

**[Documentation](https://www.php.net/manual/en/function.symlink.php)**
## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [File System](filesystem.html)
+ [Soft Delete](soft-delete.html)
