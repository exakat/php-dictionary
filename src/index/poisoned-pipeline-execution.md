# Poisoned Pipeline Execution (PPE)
Poisoned Pipeline Execution, or ``PPE``, is a CI/CD security attack in which an attacker injects malicious code into a repository's CI/CD pipeline configuration or triggered workflow, causing the pipeline to execute attacker-controlled code in a trusted environment.

The attack exploits the automatic execution of pipeline definitions when a pull request or commit is made. Because these pipelines often have access to secrets, tokens, deployment credentials, and cloud infrastructure, a successful ``PPE`` attack can lead to secret exfiltration, artifact tampering, supply chain compromise, or full environment takeover.

There are two main variants:

+ Direct ``PPE``, ``D-PPE``: the attacker modifies the pipeline configuration file directly in their branch
+ Indirect ``PPE``, ``I-PPE``: the attacker modifies a file consumed by the pipeline rather than the pipeline definition itself

Mitigations include: requiring human approval before running pipelines on external pull requests, pinning actions to full commit SHAs, restricting secret access to protected branches, and auditing pipeline definitions as part of code review.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/poisoned-pipeline-execution.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/poisoned-pipeline-execution.html","name":"Poisoned Pipeline Execution (PPE)","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 10 Sep 2026 20:18:51 +0000","dateModified":"Thu, 10 Sep 2026 20:18:51 +0000","description":"Poisoned Pipeline Execution, or PPE, is a CI\/CD security attack in which an attacker injects malicious code into a repository's CI\/CD pipeline configuration or triggered workflow, causing the pipeline to execute attacker-controlled code in a trusted environment","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/poisoned-pipeline-execution.html"]}],"alternateName":["ppe"],"keywords":["security","vulnerability","concept","acronym"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/pipeline.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/ci.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cd.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/supply-chain-attack.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/security.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.cidersecurity.io\/blog\/research\/ppe-poisoned-pipeline-execution\/"},{"@type":"CreativeWork","name":"GitHub Actions: Security hardening","url":"https:\/\/docs.github.com\/en\/actions\/security-guides\/security-hardening-for-github-actions"},{"@type":"CreativeWork","name":"Top 10 CI\/CD Security Risks","url":"https:\/\/www.cidersecurity.io\/top-10-cicd-security-risks\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"poisoned-pipeline-execution"}]}]}</script>
**[Documentation](https://www.cidersecurity.io/blog/research/ppe-poisoned-pipeline-execution/)**
## See Also

+ [GitHub Actions: Security hardening](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
+ [Top 10 CI/CD Security Risks](https://www.cidersecurity.io/top-10-cicd-security-risks/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Pipeline](pipeline.html)
+ [Continuous Integration (CI)](ci.html)
+ [Continuous Delivery (CD)](cd.html)
+ [Supply Chain Attack](supply-chain-attack.html)
+ [Security](security.html)
