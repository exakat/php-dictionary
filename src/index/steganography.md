# Steganography
Steganography is the practice of concealing a file, message, image, or video within another file, message, image, or video. Unlike cryptography, which makes content unreadable, steganography aims to hide the very existence of the secret communication.

In web development, steganography is most commonly associated with hiding data within image files. This can be achieved by embedding information in the least significant bits of pixel data, appending data after image metadata, or exploiting image format specifications to store hidden payloads.

Common techniques include:

+ ``LSB``, Least Significant Bit, insertion, where the least significant bits of pixel color values are modified to encode secret data.
+ Metadata injection, where hidden information is stored in EXIF or other image metadata fields.
+ Appending data after the image's end-of-file marker, which most image viewers ignore.
+ Exploiting comments sections within image formats like JPEG or PNG.

Steganography can be used for legitimate purposes such as digital watermarking and covert communication, but it is also employed in malicious contexts for data ex-filtration, command-and-control communication, or smuggling payloads past security filters.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/steganography.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/steganography.html","name":"Steganography","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Fri, 04 Sep 2026 09:39:36 +0000","dateModified":"Fri, 04 Sep 2026 09:39:36 +0000","description":"Steganography is the practice of concealing a file, message, image, or video within another file, message, image, or video","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/steganography.html"]}],"keywords":["security","image","data-hiding"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/image.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/security.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/gd.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/imagick.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/exif.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/data-hiding.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/en.wikipedia.org\/wiki\/Steganography"},{"@type":"CreativeWork","name":"Steganography in Images with PHP","url":"https:\/\/www.hashbangcode.com\/article\/steganography-images-php"},{"@type":"CreativeWork","name":"Security through Obscurity","url":"https:\/\/help.owasp-juice.shop\/part2\/security-through-obscurity.html"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"steganography"}]}]}</script>
```php
<?php

    // Example: hiding a secret message in the least significant bits of an image
    $source = imagecreatefrompng('cover.png');
    $secret = 'Hidden message';
    $bits = '';
    
    for ($i = 0; $i < strlen($secret); $i++) {
        $bits .= str_pad(decbin(ord($secret[$i])), 8, '0', STR_PAD_LEFT);
    }
    
    $bitIndex = 0;
    for ($y = 0; $y < imagesy($source) && $bitIndex < strlen($bits); $y++) {
        for ($x = 0; $x < imagesx($source) && $bitIndex < strlen($bits); $x++) {
            $rgb = imagecolorat($source, $x, $y);
            $r = ($rgb >> 16) & 0xFF;
            $g = ($rgb >> 8) & 0xFF;
            $b = $rgb & 0xFF;
            
            if ($bitIndex < strlen($bits)) {
                $r = ($r & 0xFE) | $bits[$bitIndex++];
            }
            if ($bitIndex < strlen($bits)) {
                $g = ($g & 0xFE) | $bits[$bitIndex++];
            }
            if ($bitIndex < strlen($bits)) {
                $b = ($b & 0xFE) | $bits[$bitIndex++];
            }
            
            imagesetpixel($source, $x, $y, imagecolorallocate($source, $r, $g, $b));
        }
    }
    
    imagepng($source, 'stego.png');
    imagedestroy($source);

?>
```

**[Documentation](https://en.wikipedia.org/wiki/Steganography)**
## See Also

+ [Steganography in Images with PHP](https://www.hashbangcode.com/article/steganography-images-php)
+ [Security through Obscurity](https://help.owasp-juice.shop/part2/security-through-obscurity.html)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [](https://www.php.net/)

## Related

+ [Image](image.html)
+ [Security](security.html)
+ [Graphic Draw (GD)](gd.html)
+ [imagick](imagick.html)
+ [EXIF (Exchangeable Image File Format)](exif.html)
+ [Data Hiding](data-hiding.html)
