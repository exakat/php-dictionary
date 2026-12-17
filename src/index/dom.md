# Document Object Model (DOM)
The Document Object Model, also called DOM, is a programming interface for HTML and XML documents. It represents the document as a tree of nodes that can be traversed, queried, and modified.

PHP provides the ``dom`` extension, which implements the W3C DOM specification via classes such as ``DOMDocument``, ``DOMElement``, ``DOMNode``, ``DOMXPath``, and ``DOMNodeList``.

PHP 8.4 introduced ``Dom\HTMLDocument`` and ``Dom\XMLDocument`` as improved, spec-compliant replacements for the legacy ``DOMDocument``, with better error handling and HTML5 parsing.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dom.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dom.html","name":"Document Object Model (DOM)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 25 Aug 2026 19:12:45 +0000","dateModified":"Tue, 25 Aug 2026 19:12:45 +0000","description":"The Document Object Model, also called DOM, is a programming interface for HTML and XML documents","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dom.html"]}],"alternateName":["document-object-model"],"keywords":["xml","html","acronym","extension","dom"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/xml.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/html.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/domxml.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/simplexml.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/xmlreader.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/xmlwriter.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/javascript.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/domchildnode.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/domparentnode.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/svg.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/book.dom.php"},{"@type":"CreativeWork","name":"Guide to PHP 8.4 new DOM Selector Feature","url":"https:\/\/scrapfly.io\/blog\/posts\/php-84-new-dom-selector"},{"@type":"CreativeWork","name":"The Evolution of the DOM: HTML5 Support in PHP 8.4","url":"https:\/\/dophp.dev\/posts\/the-evolution-of-the-dom-html5-support-in-php-84"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.43","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"dom"}]}]}</script>
```php
<?php

    $doc = new DOMDocument();
    $doc->loadHTML('<p class="greeting">Hello, <strong>world</strong></p>');
    
    $xpath = new DOMXPath($doc);
    $nodes = $xpath->query('//p[@class="greeting"]/strong');
    
    foreach ($nodes as $node) {
        echo $node->textContent; // world
    }

?>
```

**[Documentation](https://www.php.net/manual/en/book.dom.php)**
## See Also

+ [Guide to PHP 8.4 new DOM Selector Feature](https://scrapfly.io/blog/posts/php-84-new-dom-selector)
+ [The Evolution of the DOM: HTML5 Support in PHP 8.4](https://dophp.dev/posts/the-evolution-of-the-dom-html5-support-in-php-84)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [dom](https://www.php.net/dom)

## Related

+ [Extensible Markup Language (XML)](xml.html)
+ [HyperText Markup Language (HTML)](html.html)
+ [DOM](domxml.html)
+ [SimpleXML](simplexml.html)
+ [XMLReader](xmlreader.html)
+ [XMLwriter](xmlwriter.html)
+ [Javascript](javascript.html)
+ [DOMChildNode](domchildnode.html)
+ [DOMParentNode](domparentnode.html)
+ [Scalable Vector Graphics (SVG)](svg.html)
