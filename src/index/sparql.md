# SPARQL
``SPARQL`` is a query language for RDF, Resource Description Framework, data stores.

``SPARQL`` is used to query and manipulate data stored in RDF format, which represents information as subject-predicate-object triples.

PHP has libraries for interacting with ``SPARQL`` endpoints and RDF databases.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sparql.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sparql.html","name":"SPARQL","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Sat, 29 Aug 2026 07:36:25 +0000","dateModified":"Sat, 29 Aug 2026 07:36:25 +0000","description":"SPARQL is a query language for RDF, Resource Description Framework, data stores","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sparql.html"]}],"keywords":["query language","database"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/query.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/rdf-triple-store.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/rdf.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/graph-database.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nosql-database.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.w3.org\/TR\/sparql11-overview\/"},{"@type":"CreativeWork","name":"SPARQL 1.1 Query Language","url":"https:\/\/www.w3.org\/TR\/sparql11-query\/"},{"@type":"CreativeWork","name":"SPARQL Query Language 1.2","url":"https:\/\/www.w3.org\/TR\/sparql12-query\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"sparql"}]}]}</script>
```php
<?php

    use BorderCloud\SPARQL\SparqlClient;
    
    $endpoint = "https://query.example.com/sparql";
    $sc = new SparqlClient();
    $sc->setEndpointRead($endpoint);
    //$sc->setMethodHTTPRead("GET");
    $q = "select *  where {?x ?y ?z.} LIMIT 5";
    $rows = $sc->query($q, 'rows');
    $err = $sc->getErrors();
    if ($err) {
        print_r($err);
        throw new Exception(print_r($err, true));
    }
    
    foreach ($rows["result"]["variables"] as $variable) {
        printf("%-20.20s", $variable);
        echo '|';
    }
    echo "\n";

?>
```

**[Documentation](https://www.w3.org/TR/sparql11-overview/)**
## See Also

+ [SPARQL 1.1 Query Language](https://www.w3.org/TR/sparql11-query/)
+ [SPARQL Query Language 1.2](https://www.w3.org/TR/sparql12-query/)

## Composer packages

+ [easyrdf/easyrdf](https://packagist.org/packages/easyrdf/easyrdf)
+ [madbob/sparqler](https://packagist.org/packages/madbob/sparqler)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Query](query.html)
+ [RDF Triple Store](rdf-triple-store.html)
+ [RDF (Resource Description Framework)](rdf.html)
+ [Graph Database](graph-database.html)
+ [Nosql Database](nosql-database.html)

## Related packages

+ [easyrdf/easyrdf](https://packagist.org/packages/easyrdf/easyrdf)
+ [madbob/sparqler](https://packagist.org/packages/madbob/sparqler)
