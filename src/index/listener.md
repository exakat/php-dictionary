# Listener
A listener, or event listener, also called a subscriber in pub/sub terminology, is a callable function that is registered to handle a specific event or message when it is dispatched. Listeners are a core concept in event-driven and pub/sub architectures.

Listeners are commonly registered with an event dispatcher. When an event is dispatched, the dispatcher calls all registered listeners for that event type, passing the event object as an argument. Listeners may be prioritised, stoppable, or asynchronous.

PSR-14 standardises the event dispatcher interface, making listeners interoperable across frameworks. Symfony's EventDispatcher, Laravel's Events system, and many other frameworks implement this pattern.

A listener differs from an observer in that listeners are usually registered externally on a dispatcher, while observers are typically attached directly to the subject object they watch.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/listener.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/listener.html","name":"Listener","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Sun, 30 Aug 2026 14:48:50 +0000","dateModified":"Sun, 30 Aug 2026 14:48:50 +0000","description":"A listener, or event listener, also called a subscriber in pub\/sub terminology, is a callable function that is registered to handle a specific event or message when it is dispatched","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/listener.html"]}],"alternateName":["event-listener","subscriber"],"keywords":["architecture","messaging","psr"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pubsub.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/event-driven.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/message-bus.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/observer.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/decoupling.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/callback.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/hook.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php-fig.org\/psr\/psr-14\/"},{"@type":"CreativeWork","name":"Events and Event Listeners","url":"https:\/\/symfony.com\/doc\/current\/event_dispatcher.html"},{"@type":"CreativeWork","name":"Laravel Events","url":"https:\/\/laravel.com\/docs\/events"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"listener"}]}]}</script>
```php
<?php

// PSR-14 compliant listener
use App\Event\UserRegisteredEvent;

final class SendWelcomeEmailListener
{
    public function __invoke(UserRegisteredEvent $event): void
    {
        $user = $event->getUser();
        // send welcome email to $user->getEmail()
    }
}

// Registering the listener (Symfony example)
// In services.yaml:
// App\Listener\SendWelcomeEmailListener:
//     tags:
//         - { name: kernel.event_listener, event: App\Event\UserRegisteredEvent }

?>
```

**[Documentation](https://www.php-fig.org/psr/psr-14/)**
## See Also

+ [Events and Event Listeners](https://symfony.com/doc/current/event_dispatcher.html)
+ [Laravel Events](https://laravel.com/docs/events)

## Composer packages

+ [symfony/event-dispatcher](https://packagist.org/packages/symfony/event-dispatcher)
+ [league/event](https://packagist.org/packages/league/event)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Pub/Sub](pubsub.html)
+ [Event Driven](event-driven.html)
+ [Message Bus](message-bus.html)
+ [Observer Design Pattern](observer.html)
+ [Decoupling](decoupling.html)
+ [Callbacks](callback.html)
+ [Hook](hook.html)

## Related packages

+ [symfony/event-dispatcher](https://packagist.org/packages/symfony/event-dispatcher)
+ [league/event](https://packagist.org/packages/league/event)
