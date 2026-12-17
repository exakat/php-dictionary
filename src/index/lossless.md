# Lossless
Lossless refers to any encoding, compression, or conversion process that preserves all of the original data exactly. After a lossless operation, the original content can be reconstructed bit-for-bit from the encoded form.

In image processing, lossless formats such as PNG and GIF use lossless compression: every pixel is preserved and no image quality is sacrificed to reduce file size. Lossless compression is suited to images with sharp edges, text, icons, and screenshots, where artefacts introduced by lossy compression would be visible.

In data serialisation and encoding, lossless round-trips guarantee that encoding then decoding returns the original input, with no data truncated or altered.

PHP's GD extension produces lossless output with ``imagepng()`` and ``imagegif()``. The compression level passed to ``imagepng()`` affects file size but not image fidelity.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lossless.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lossless.html","name":"Lossless","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 17:13:19 +0000","dateModified":"Thu, 17 Dec 2026 17:13:19 +0000","description":"Lossless refers to any encoding, compression, or conversion process that preserves all of the original data exactly","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lossless.html"]}],"alternateName":["lossless-compression"],"keywords":["image","compression","format"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/lossy.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/compression.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/png.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/gif.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/image.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/encode.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/decode.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Lossless_compression"},{"@type":"CreativeWork","name":"What Is Lossless Audio?","url":"https:\/\/www.howtogeek.com\/744383\/what-is-lossless-audio\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.43","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"lossless"}]}]}</script>
```php
<?php

// PNG is lossless: every pixel survives the encode/decode cycle
$image = imagecreatefrompng('original.png');
imagepng($image, 'copy.png', 6); // level 6 compression, still lossless
imagedestroy($image);

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Lossless_compression)**
## See Also

+ [What Is Lossless Audio?](https://www.howtogeek.com/744383/what-is-lossless-audio/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [gd](https://www.php.net/gd)
+ [imagick/imagick](https://packagist.org/packages/imagick/imagick)

## Related

+ [Lossy](lossy.html)
+ [Compression](compression.html)
+ [Portable Network Graphics (PNG)](png.html)
+ [Graphics Interchange Format (GIF)](gif.html)
+ [Image](image.html)
+ [Encode](encode.html)
+ [Decode](decode.html)
