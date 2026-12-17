# Installation
Installation covers two distinct things that share a name but happen at different layers.

PHP installation is the process of getting the PHP runtime itself onto a machine so that any PHP script can be executed at all. Depending on the platform and the intended use, this can mean installing a prebuilt package through an operating system's package manager, such as apt on Debian and Ubuntu, dnf on Fedora, or Homebrew on macOS; downloading official prebuilt binaries for Windows; running an all-in-one local development stack such as XAMPP, MAMP, or WAMP that bundles PHP with a web server and a database; pulling an official php Docker image for containerized environments; or compiling PHP from source with ./configure, make, and make install for full control over which extensions and build flags are enabled. It is typically followed by configuring php.ini to enable the required extensions and set runtime directives, and verified by running php -v from the command line or checking the output of ``phpinfo()`` through a web server. Multiple PHP versions can coexist on the same machine using version managers or separate installation prefixes, which is common when maintaining several projects with different version requirements. This step is done once per machine, or once per PHP version on that machine.

PHP application installation, by contrast, assumes the runtime already exists and instead sets up one particular application or library written with PHP so that it becomes usable. For a library, this usually means ``composer install``, which reads composer.json and downloads the declared dependencies into vendor/. For a full application such as WordPress, Drupal, or a bespoke project, it typically also involves creating a configuration file, initializing a database schema, and setting file and directory permissions, often walked through by a first-run install wizard in the browser or a documented sequence of console commands. Application installation is repeated for every project and every environment, and is a separate concern from ``deploy``, which is about publishing an already-installed application to a live server.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/installation.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/installation.html","name":"Installation","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 16:08:44 +0000","dateModified":"Thu, 17 Dec 2026 16:08:44 +0000","description":"Installation covers two distinct things that share a name but happen at different layers","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/installation.html"]}],"alternateName":["install","setup"],"keywords":["sdlc","configuration","concept"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/docker.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/composer.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/extension.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/deploy.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/install.php"},{"@type":"CreativeWork","name":"Install PHP 8 on AlmaLinux and Rocky Linux 9","url":"https:\/\/baransel.dev\/post\/install-php-8-almalinux-rocky-linux-9\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"installation"}]}]}</script>
**[Documentation](https://www.php.net/manual/en/install.php)**
## See Also

+ [Install PHP 8 on AlmaLinux and Rocky Linux 9](https://baransel.dev/post/install-php-8-almalinux-rocky-linux-9/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Docker](docker.html)
+ [Composer](composer.html)
+ [Extensions](extension.html)
+ [Deployment](deploy.html)
