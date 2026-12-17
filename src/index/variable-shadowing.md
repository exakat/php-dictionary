# Variable Shadowing
Variable shadowing is the confusion between variables of the same name, but of different context. 

Variable shadowing happens in different situations: 

+ With local variables, by defining it several times in the same context, and starting a new usage.
+ With local variables, by defining it once as parameter, once as local variable, once as blind variable in a ``foreach()``, these are 2 distinct situations
+ With static variables, after it was a local variable
+ With global variables, where a local variable and a global one carry the same name
+ With structures like ``foreach()`` and ``catch()``, which creates variables that actually overwrite existing ones, but are not perceived as such by a human coder

Such patterns sow confusion and lead to bugs. Given the context, the shadow may be intermittent: for example, a variable changes content and type only when an exception is caught.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/variable-shadowing.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/variable-shadowing.html","name":"Variable Shadowing","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Variable shadowing is the confusion between variables of the same name, but of different context","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/variable-shadowing.html"]}],"alternateName":["shadow"],"keywords":["variable","bug"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/variable.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/close-naming.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Variable_shadowing"},{"@type":"CreativeWork","name":"The Hidden Bug in Go: Variable Shadowing Explained","url":"https:\/\/dev.to\/rijultp\/the-hidden-bug-in-go-variable-shadowing-explained-4e6f"},{"@type":"CreativeWork","name":"Variable Shadowing in Python","url":"https:\/\/www.geeksforgeeks.org\/python\/variable-shadowing-in-python\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"variable-shadowing"}]}]}</script>
```php
<?php

$trunk = 4;

function forage() {
    $trunk = 3;

    static $trunk; // No assignation, but $trunk is not NULL, on the first call

    global $trunk; // $trunk is not static anymore, and is 4

    $array = ['a', 'b', 'c'];
    try {
        foreach($array as $trunk) {
            echo $trunk;
        }
    } catch (Exception $trunk) {
        // $trunk becoms an exception, if it happens
    }

    // finally, $trunk becomes 5, stays global
    $trunk = 5;
}

forage();
echo $trunk;

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Variable_shadowing)**
## See Also

+ [The Hidden Bug in Go: Variable Shadowing Explained](https://dev.to/rijultp/the-hidden-bug-in-go-variable-shadowing-explained-4e6f)
+ [Variable Shadowing in Python](https://www.geeksforgeeks.org/python/variable-shadowing-in-python/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Variables](variable.html)
+ [Close Naming](close-naming.html)
