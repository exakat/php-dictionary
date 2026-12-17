# Passphrase
A passphrase is a longer and more critical password. It may be build by combining several words, hence building a phrase.

Because a passphrase is typically longer than a conventional password, often four or more randomly chosen words following the ``Diceware`` method, it carries substantially more entropy while remaining easier for a human to memorize and type than an equivalent-strength string of random characters and symbols.

Passphrases used as passwords are hashed and verified like any other password with ``password_hash()``/``password_verify()``, using the ``bcrypt`` or ``Argon2`` algorithms. They are also common as input to key-derivation functions: ``sodium_crypto_pwhash()`` in the ``sodium`` extension derives a fixed-length encryption or signing key from a passphrase and a salt, and OpenSSL private keys are frequently protected with a passphrase supplied to ``openssl_pkey_export()`` or the ``openssl`` command-line tool.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/passphrase.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/passphrase.html","name":"Passphrase","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Mon, 07 Sep 2026 09:28:18 +0000","dateModified":"Mon, 07 Sep 2026 09:28:18 +0000","description":"A passphrase is a longer and more critical password","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/passphrase.html"]}],"keywords":["concept","authentication","security"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/password-ext.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/password.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/ssl.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/word-combinaison.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Passphrase"},{"@type":"CreativeWork","name":"Generate Secure, Memorable Passphrases in PHP with PHP Passphrase","url":"https:\/\/laravel-news.com\/generate-secure-memorable-passphrases-in-php-with-php-passphrase"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"passphrase"}]}]}</script>
**[Documentation](https://en.wikipedia.org/wiki/Passphrase)**
## See Also

+ [Generate Secure, Memorable Passphrases in PHP with PHP Passphrase](https://laravel-news.com/generate-secure-memorable-passphrases-in-php-with-php-passphrase)

## Composer packages

+ [](https://packagist.org/packages/)
+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Password API](password-ext.html)
+ [Password](password.html)
+ [Secure Sockets Layer (SSL)](ssl.html)
+ [Word Combination](word-combinaison.html)
