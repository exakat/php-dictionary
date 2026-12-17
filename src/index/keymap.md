# Keymap
A keymap, in the context of the GNU ``Readline`` library that backs PHP's ``readline`` extension, is a table that associates key sequences, such as a single keystroke, a Ctrl combination, or an Escape-prefixed Meta sequence, with an editing command: move to the start of the line, delete the previous word, recall the next history entry, and so on. ``Readline`` ships with several built-in keymaps, the most common being ``emacs-standard``, the default, and ``vi-command``/``vi-insert`` for Vi-style editing, plus ``emacs-meta`` and ``emacs-ctlx`` for Emacs prefix sequences.

The active keymap is normally chosen once, either with ``set editing-mode emacs`` or ``set editing-mode vi`` in the ``Readline`` init file, conventionally ``~/.inputrc`` or the file pointed at by the ``INPUTRC`` environment variable, and custom bindings can be added inside ``$if mode=vi`` / ``$endif`` conditional blocks that target a specific keymap.

PHP does not expose keymap manipulation as its own API: the ````Readline```` extension is a thin wrapper around the system ``Readline``, or libedit library, and it simply inherits whichever keymap that library was configured with when the process starts. This has two practical consequences:

+ Switching between Emacs-style and Vi-style editing for ``readline()`` calls, and for the interactive shell started with ``php -a``, is done outside PHP, by editing the init file consulted by the underlying library.
+ On systems where the ``readline`` extension is compiled against libedit rather than true GNU ``Readline``, most notably the default PHP builds on macOS, several functions tied to ``Readline``'s full history and keymap-reload machinery, such as ``readline_read_init_file()``, are unavailable, because libedit only emulates a subset of the GNU ``Readline`` API.

Keymaps only affect interactive line editing; they have no bearing on the PHP language itself.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/keymap.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/keymap.html","name":"Keymap","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 11:11:31 +0000","dateModified":"Thu, 17 Dec 2026 11:11:31 +0000","description":"A keymap, in the context of the GNU Readline library that backs PHP's readline extension, is a table that associates key sequences, such as a single keystroke, a Ctrl combination, or an Escape-prefixed Meta sequence, with an editing command: move to the start of the line, delete the previous word, recall the next history entry, and so on","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/keymap.html"]}],"alternateName":["key-binding","keybinding","keybindings"],"keywords":["cli","extension","configuration"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/readline.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/repl.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/cli.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/extension.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/tiswww.case.edu\/php\/chet\/readline\/readline.html#SEC10"},{"@type":"CreativeWork","name":"PHP: readline","url":"https:\/\/www.php.net\/manual\/en\/book.readline.php"},{"@type":"CreativeWork","name":"libedit","url":"https:\/\/www.thrysoee.dk\/editline\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"keymap"}]}]}</script>
**[Documentation](https://tiswww.case.edu/php/chet/readline/readline.html#SEC10)**
## See Also

+ [PHP: readline](https://www.php.net/manual/en/book.readline.php)
+ [libedit](https://www.thrysoee.dk/editline/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [readline](https://www.php.net/readline)

## Related

+ [Readline](readline.html)
+ [Read Eval Print Loop (REPL)](repl.html)
+ [Command Line Interface (CLI)](cli.html)
+ [Extensions](extension.html)
