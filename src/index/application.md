# Application
An application is a software program designed to perform specific tasks for end users. PHP applications can take many forms: web applications served over HTTP, command-line tools, background daemons, REST APIs, batch-processing scripts, etc.

PHP applications are typically structured around a framework or architecture pattern, like MVC, ADR, hexagonal architecture, etc. and a dependency-injection container. The entry point is usually a single ``index.php`` for web apps, or a CLI script invoked via the shell.

PHP applications excel at connecting to various sources of information, to collect, process and store data.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/application.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/application.html","name":"Application","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Fri, 28 Aug 2026 10:13:29 +0000","dateModified":"Fri, 28 Aug 2026 10:13:29 +0000","description":"An application is a software program designed to perform specific tasks for end users","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/application.html"]}],"keywords":["application"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/tui.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cli.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/desktop-app.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mobile-app.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/web-app.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mvc.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/adr.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/rest-api.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/api.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/graphql.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/grpc.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/saas.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/paas.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/iaas.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/microservice.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/monolith.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/spa.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cms.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/nativephp.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/hexagonal.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/clean-architecture.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Application_software"},{"@type":"CreativeWork","name":"Namespaces","url":"https:\/\/www.php.net\/manual\/en\/language.namespaces.php"},{"@type":"CreativeWork","name":"PHP-FIG: PSR Standards","url":"https:\/\/www.php-fig.org\/psr\/"},{"@type":"CreativeWork","name":"The Twelve-Factor App","url":"https:\/\/12factor.net\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"application"}]}]}</script>
```php
<?php

    declare(strict_types=1);
    
    // Bootstrap the application
    require __DIR__ . '/vendor/autoload.php';
    
    // Route incoming HTTP request
    $uri    = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH);
    $method = $_SERVER['REQUEST_METHOD'] ?? 'GET';
    
    $router = new Router();
    $router->get('/',      [HomeController::class,  'index']);
    $router->get('/about', [AboutController::class, 'index']);
    
    $response = $router->dispatch($method, $uri);
    $response->send();

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Application_software)**
## See Also

+ [Namespaces](https://www.php.net/manual/en/language.namespaces.php)
+ [PHP-FIG: PSR Standards](https://www.php-fig.org/psr/)
+ [The Twelve-Factor App](https://12factor.net/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Terminal User Interface (TUI)](tui.html)
+ [Command Line Interface (CLI)](cli.html)
+ [Desktop Application](desktop-app.html)
+ [Mobile Application](mobile-app.html)
+ [Web Application](web-app.html)
+ [Model - View - Controller (MVC)](mvc.html)
+ [Architectural Decision Record (ADR)](adr.html)
+ [REST API](rest-api.html)
+ [Application Programming Interface (API)](api.html)
+ [GraphQL](graphql.html)
+ [gRPC (Google Remote Procedure Call)](grpc.html)
+ [Software-as-a-Service (SAAS)](saas.html)
+ [PaaS](paas.html)
+ [IaaS](iaas.html)
+ [Microservice](microservice.html)
+ [Monolith](monolith.html)
+ [Single Page Application (SPA)](spa.html)
+ [Content Management System (CMS)](cms.html)
+ [NativePHP](nativephp.html)
+ [Hexagonal Architecture](hexagonal.html)
+ [Clean Architecture](clean-architecture.html)
