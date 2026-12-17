# disable\_functions
The ``disable_functions`` PHP directive prevents specific native functions from being called by the code. It takes a comma-separated list of function names, such as ``exec, shell_exec, system, passthru, popen``, and makes those functions unavailable at runtime, even when they are compiled into PHP.

This directive can only be set in the ``php.ini`` file, a virtual host configuration, or the server configuration: it is read at startup and cannot be changed with ``ini_set()`` in the code. A script that tries to call a disabled function gets a fatal error, and the function appears as undefined.

``disable_functions`` only works on native functions and extension functions. It cannot disable a custom function: this can be achieved by defining the forbidden function in the code and making it emit a warning or do nothing. A disabled function may also be redefined as a custom function, which is why it is not a complete protection on its own.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/disable_functions.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/disable_functions.html","name":"disable_functions","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 10 Nov 2026 11:31:16 +0000","dateModified":"Tue, 10 Nov 2026 11:31:16 +0000","description":"The disable_functions PHP directive prevents specific native functions from being called by the code","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/disable_functions.html"]}],"keywords":["directive","security"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/disable-functions.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/disable-classes.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/disable.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/function.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/directive.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/attack-surface.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/phpinfo.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/ini.core.php#ini.disable-functions"},{"@type":"CreativeWork","name":"Disabling functions using the PHP disable_functions directive","url":"https:\/\/kb.hosting.com\/docs\/php-disable_functions-directive"},{"@type":"CreativeWork","name":"How to enable\/disable PHP native functions \u2013 php.ini","url":"https:\/\/inspector.dev\/how-to-enable-disable-php-native-functions-php-ini-tutorial\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"disable_functions"}]}]}</script>
**[Documentation](https://www.php.net/manual/en/ini.core.php#ini.disable-functions)**
## See Also

+ [Disabling functions using the PHP disable_functions directive](https://kb.hosting.com/docs/php-disable_functions-directive)
+ [How to enable/disable PHP native functions – php.ini](https://inspector.dev/how-to-enable-disable-php-native-functions-php-ini-tutorial/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Disable Functions](disable-functions.html)
+ [Disable Classes](disable-classes.html)
+ [Disable](disable.html)
+ [Functions](function.html)
+ [Directives](directive.html)
+ [Attack Surface](attack-surface.html)
+ [phpinfo()](phpinfo.html)
