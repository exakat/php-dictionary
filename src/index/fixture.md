# Fixture
A fixture is a set of test data. They are used to set up the environment in a known state, so that to run the test in good conditions.

Fixtures typically populate a database, a filesystem, or an object graph with predictable values before a test runs, and are torn down afterward so that one test cannot leak state into the next. With ``PHPUnit``, this is often done through ``setUp()`` and ``tearDown()`` methods, or through dedicated fixture files loaded per test case or test suite.

Good fixtures make tests deterministic and repeatable: the same input state produces the same result every time, regardless of the order in which tests run or what ran before them. Poorly managed fixtures, by contrast, are a common source of flaky tests, since hidden dependencies between tests can make outcomes depend on execution order.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/fixture.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/fixture.html","name":"Fixture","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Tue, 10 Nov 2026 11:31:16 +0000","dateModified":"Tue, 10 Nov 2026 11:31:16 +0000","description":"A fixture is a set of test data","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/fixture.html"]}],"keywords":["test"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mock.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/dataset.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/phpunit.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/mocking.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/spy.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/test-double.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/test-framework.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Test_fixture"},{"@type":"CreativeWork","name":"Fixtures in PHPUnit","url":"https:\/\/docs.phpunit.de\/en\/12.5\/fixtures.html"},{"@type":"CreativeWork","name":"Working with fixture data in your tests","url":"https:\/\/dyrynda.com.au\/blog\/working-with-test-fixtures"},{"@type":"CreativeWork","name":"Fixture Factory in PHP","url":"https:\/\/medium.com\/ticketswap\/fixture-factory-in-php-7969efd9c5d7"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"fixture"}]}]}</script>
**[Documentation](https://en.wikipedia.org/wiki/Test_fixture)**
## See Also

+ [Fixtures in PHPUnit](https://docs.phpunit.de/en/12.5/fixtures.html)
+ [Working with fixture data in your tests](https://dyrynda.com.au/blog/working-with-test-fixtures)
+ [Fixture Factory in PHP](https://medium.com/ticketswap/fixture-factory-in-php-7969efd9c5d7)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Mock](mock.html)
+ [Dataset](dataset.html)
+ [PHPunit](phpunit.html)
+ [Mocking](mocking.html)
+ [Spy](spy.html)
+ [Test Double](test-double.html)
+ [Test Framework](test-framework.html)
