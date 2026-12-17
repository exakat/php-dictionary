# RDF (Resource Description Framework)
RDF, Resource Description Framework, is a W3C standard model for describing and exchanging data on the Web. Data is expressed as triples of the form subject-predicate-object, such as 'PHP hasType Language', which together form a directed graph of statements.

RDF underpins the Semantic Web and Linked Data initiatives: resources are identified by URIs, statements can be serialized in several formats such as RDF/XML, Turtle, N-Triples and JSON-LD, and collections of triples are queried with SPARQL.

Libraries such as EasyRdf provide an API to parse, build, and serialize RDF data, and to query a remote or local triple store.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/rdf.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/rdf.html","name":"RDF (Resource Description Framework)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Wed, 02 Sep 2026 15:09:14 +0000","dateModified":"Wed, 02 Sep 2026 15:09:14 +0000","description":"RDF, Resource Description Framework, is a W3C standard model for describing and exchanging data on the Web","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/rdf.html"]}],"alternateName":["resource-description-framework"],"keywords":["standard","semantic-web","acronym"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/rdf-triple-store.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/triple.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/sparql.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/graph-database.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/semantic-analysis.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/xml.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/json-ld.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.w3.org\/RDF\/"},{"@type":"CreativeWork","name":"RDF 1.1 Primer","url":"https:\/\/www.w3.org\/TR\/rdf11-primer\/"},{"@type":"CreativeWork","name":"EasyRdf","url":"https:\/\/www.easyrdf.org\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"rdf"}]}]}</script>
```php
<?php

    $graph = new EasyRdf\Graph('http://example.com/data');
    $graph->add('http://example.com/data#me', 'foaf:name', 'Alice');
    echo $graph->serialise('turtle');

?>
```

**[Documentation](https://www.w3.org/RDF/)**
## See Also

+ [RDF 1.1 Primer](https://www.w3.org/TR/rdf11-primer/)
+ [EasyRdf](https://www.easyrdf.org/)

## Composer packages

+ [easyrdf/easyrdf](https://packagist.org/packages/easyrdf/easyrdf)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [RDF Triple Store](rdf-triple-store.html)
+ [Triple](triple.html)
+ [SPARQL](sparql.html)
+ [Graph Database](graph-database.html)
+ [Semantic Analysis](semantic-analysis.html)
+ [Extensible Markup Language (XML)](xml.html)
+ [JSON for Linking Data (JSON-LD)](json-ld.html)

## Related packages

+ [easyrdf/easyrdf](https://packagist.org/packages/easyrdf/easyrdf)
