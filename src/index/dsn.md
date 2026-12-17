# Data Source Name (DSN)
A ``DSN`` is a string that describes a database location and access. 

The format of a DSN is usually specified by the target database. For example: 

+ MySQL: ``mysql:host=localhost;dbname=test``
+ Oracle: ``oci:dbname=//localhost:1521/mydb``
+ PostgreSQL: ``pgsql:host=localhost;port=5432;dbname=testdb;user=yes;password=mypass``
+ SQLite: ``sqlite:/opt/databases/mydb.sq3``

DSN is closely related to the PDO extension.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dsn.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dsn.html","name":"Data Source Name (DSN)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:30 +0000","dateModified":"Thu, 17 Dec 2026 11:11:30 +0000","description":"A DSN is a string that describes a database location and access","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dsn.html"]}],"keywords":["acronym"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/configuration.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/connection.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/database.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pdo.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/uri.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/pdo.connections.php"},{"@type":"CreativeWork","name":"PDO_MYSQL DSN","url":"https:\/\/www.php.net\/manual\/en\/ref.pdo-mysql.connection.php"},{"@type":"CreativeWork","name":"PDO_PGSQL DSN","url":"https:\/\/www.php.net\/manual\/en\/ref.pdo-pgsql.connection.php"},{"@type":"CreativeWork","name":"PDO_SQLITE DSN","url":"https:\/\/www.php.net\/manual\/en\/ref.pdo-sqlite.connection.php"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"dsn"}]}]}</script>
```php
<?php

    $dbh = new PDO('mysql:host=localhost;dbname=test', $user, $pass);

?>
```

**[Documentation](https://www.php.net/manual/en/pdo.connections.php)**
## See Also

+ [PDO_MYSQL DSN](https://www.php.net/manual/en/ref.pdo-mysql.connection.php)
+ [PDO_PGSQL DSN](https://www.php.net/manual/en/ref.pdo-pgsql.connection.php)
+ [PDO_SQLITE DSN](https://www.php.net/manual/en/ref.pdo-sqlite.connection.php)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Configuration](configuration.html)
+ [Connection](connection.html)
+ [Database](database.html)
+ [PHP Data Objects (PDO)](pdo.html)
+ [Universal Resource Identifier (URI)](uri.html)
