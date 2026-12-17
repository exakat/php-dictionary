# file\_get\_contents()
``file_get_contents()`` is a PHP native function, which reads all data from a file, in one call. The function requires the file name, or a valid URI, with its path of storage in the file system.

The function also includes options to handle concurrency with locks; to append data rather than overwrite them with ``FILE_APPEND``, and a restriction to use file in the ``include_path`` configuration.

``file_get_contents()`` returns a string, or ``false`` in case of error. The maximum size of the returned string may be limited by configuration.

``file_get_contents()`` works with streams to reach network files. It also supports wrappers, to use various predefined and custom protocols, such as ``https``, ``file``, ``zip``, etc.

<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/file_get_contents.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/file_get_contents.html","name":"file_get_contents()","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 10 Nov 2026 11:27:45 +0000","dateModified":"Tue, 10 Nov 2026 11:27:45 +0000","description":"file_get_contents() is a PHP native function, which reads all data from a file, in one call","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/file_get_contents.html"]}],"keywords":["native function","file"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/uri.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/false.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/string.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/stream.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/wrapper.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/%24http_response_header.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/file_put_contents.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php-input.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php-memory.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/file-mode.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/php-tmp.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/url.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/fread.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/http.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/max_filter_count.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/ssrf.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/stream_context_create.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/function.file-get-contents.php"},{"@type":"CreativeWork","name":"How to post data using file_get_contents in PHP ?","url":"https:\/\/www.geeksforgeeks.org\/php\/how-to-post-data-using-file_get_contents-in-php\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"file_get_contents"}]}]}</script>
```php
<?php

    $json = file_get_contents('/path/to/config.json');

?>
```

**[Documentation](https://www.php.net/manual/en/function.file-get-contents.php)**
## See Also

+ [How to post data using file_get_contents in PHP ?](https://www.geeksforgeeks.org/php/how-to-post-data-using-file_get_contents-in-php/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Universal Resource Identifier (URI)](uri.html)
+ [False](false.html)
+ [String](string.html)
+ [Stream](stream.html)
+ [Wrapper](wrapper.html)
+ [$http\_response\_header]($http_response_header.html)
+ [file\_put\_contents()](file_put_contents.html)
+ [php://input](php-input.html)
+ [php://memory](php-memory.html)
+ [File Mode](file-mode.html)
+ [php://tmp](php-tmp.html)
+ [Universal Resource Locator (URL)](url.html)
+ [fread()](fread.html)
+ [Hyper Text Transfer Protocol (HTTP)](http.html)
+ [max\_filter\_count](max_filter_count.html)
+ [Server-Side Request Forgery (SSRF)](ssrf.html)
+ [stream\_context\_create()](stream_context_create.html)
