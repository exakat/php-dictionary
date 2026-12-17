# Email
Email, short for electronic mail, is a method of exchanging digital messages between people using electronic devices. These messages can contain text, attachments, images, and other multimedia elements. Email is a widely used communication tool for both personal and professional purposes.

PHP can send emails with the ``mail()`` function. PHP doesn't receive emails, as it requires a server, so it relies on the ``imap`` extension. 

PHP also offers special filter to validate email addresses, with the filter extension.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/email.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/email.html","name":"Email","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Mon, 15 Jun 2026 11:03:58 +0000","dateModified":"Mon, 15 Jun 2026 11:03:58 +0000","description":"Email, short for electronic mail, is a method of exchanging digital messages between people using electronic devices","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/email.html"]}],"keywords":["feature"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/filter.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/smtp.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/fr\/function.mail.php"},{"@type":"CreativeWork","name":"How to Send Email in PHP: Complete Guide with Code Examples","url":"https:\/\/sendlayer.com\/blog\/how-to-send-email-in-php\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"email"}]}]}</script>
```php
<?php

$to = 'destination@example.com';
$subject = 'Test Email';
$message = 'This is a test email.';

// Send the email
mail($to, $subject, $message);

?>
```

**[Documentation](https://www.php.net/manual/fr/function.mail.php)**
## See Also

+ [How to Send Email in PHP: Complete Guide with Code Examples](https://sendlayer.com/blog/how-to-send-email-in-php/)

## Composer packages

+ [phpmailer/phpmailer](https://packagist.org/packages/phpmailer/phpmailer)
+ [symfony/mailer](https://packagist.org/packages/symfony/mailer)
+ [swiftmailer/swiftmailer](https://packagist.org/packages/swiftmailer/swiftmailer)
+ [php-imap/php-imap](https://packagist.org/packages/php-imap/php-imap)

## PHP extensions

+ [imap](https://www.php.net/imap)

## Related

+ [filter](filter.html)
+ [Simple Mail Transfer Protocol (SMTP)](smtp.html)

## Related packages

+ [phpmailer/phpmailer](https://packagist.org/packages/phpmailer/phpmailer)
+ [symfony/mailer](https://packagist.org/packages/symfony/mailer)
+ [swiftmailer/swiftmailer](https://packagist.org/packages/swiftmailer/swiftmailer)
+ [php-imap/php-imap](https://packagist.org/packages/php-imap/php-imap)
