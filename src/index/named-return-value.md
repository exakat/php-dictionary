# Named Return Values
Go lets a function declare names for its return values as part of its signature, such as ``func divmod(a, b int) (q, r int)``. Those names act as ordinary local variables, pre-initialized to their zero value, that the function can assign to throughout its body; a bare ``return`` statement, with no expression, returns their current values. Combined with ``defer``, a named return value can even be modified after the ``return`` statement has been reached but before the function actually exits, which is how Go idiomatically attaches an error to a return value from within a deferred recovery.

Naming the return values also documents, directly in the signature, what each returned position represents, which plain positional return types do not.

PHP has no named return values. A ``return`` statement always requires an explicit expression, PHP's return type declaration only names a type, never the value itself, and a returned array or object's fields are named through the value itself, not through the function's signature. The closest equivalent is documenting the meaning of each key in a returned array or object through PHPDoc, which conveys names to the reader but is not enforced or usable as an implicit accumulator the way Go's named returns are.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/named-return-value.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/named-return-value.html","name":"Named Return Values","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Wed, 02 Sep 2026 16:41:00 +0000","dateModified":"Wed, 02 Sep 2026 16:41:00 +0000","description":"Go lets a function declare names for its return values as part of its signature, such as func divmod(a, b int) (q, r int)","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/named-return-value.html"]}],"keywords":["concept","not supported"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/return.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/return-type.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/defer.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/multiple-return-value.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/go.dev\/tour\/basics\/7"},{"@type":"CreativeWork","name":"Named return values [best practice] \u00b7 YourBasic Go","url":"https:\/\/yourbasic.org\/golang\/named-return-values-parameters\/"},{"@type":"CreativeWork","name":"Go Tutorial => Named Return Values","url":"https:\/\/riptutorial.com\/go\/example\/1253\/named-return-values"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"named-return-value"}]}]}</script>
**[Documentation](https://go.dev/tour/basics/7)**
## See Also

+ [Named return values [best practice] · YourBasic Go](https://yourbasic.org/golang/named-return-values-parameters/)
+ [Go Tutorial => Named Return Values](https://riptutorial.com/go/example/1253/named-return-values)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Return](return.html)
+ [Return Type](return-type.html)
+ [Defer Statement](defer.html)
+ [Multiple Return Values](multiple-return-value.html)
