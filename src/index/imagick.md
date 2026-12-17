# imagick
``imagick`` is the native PHP extension to create and modify images using the ``ImageMagick`` library.

``imagick`` is also known by the name ``Image Magick``. It is able to convert between various formats, to edit, combine and optimize images.
<script type="application/ld+json">{"@context":["https:\/\/schema.org",{"skos":"http:\/\/www.w3.org\/2004\/02\/skos\/core#"}],"@graph":[{"@type":"DefinedTerm","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/imagick.html","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/imagick.html","name":"imagick","inDefinedTermSet":{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary"},"isPartOf":{"@id":"https:\/\/www.exakat.io\/"},"datePublished":"Thu, 17 Dec 2026 17:12:28 +0000","dateModified":"Thu, 17 Dec 2026 17:12:28 +0000","description":"imagick is the native PHP extension to create and modify images using the ImageMagick library","inLanguage":"en-US","potentialAction":[{"@type":"ReadAction","target":["https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/imagick.html"]}],"keywords":["extension"],"skos:related":[{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/gd.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/imagickexception.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/imagickpixelexception.html"},{"@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/png.html"}],"citation":[{"@type":"CreativeWork","name":"Documentation","url":"https:\/\/www.php.net\/manual\/en\/imagick.cropimage.php"},{"@type":"CreativeWork","name":"PHP Imagick by Example","url":"https:\/\/phpimagick.com\/"},{"@type":"CreativeWork","name":"Installing Imagick for PHP on AWS EC2: Everything You Need to Know","url":"https:\/\/www.jeeviacademy.com\/installing-imagick-for-php-on-aws-ec2-everything-you-need-to-know\/"}]},{"@type":"DefinedTermSet","@id":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html#dictionary","name":"The PHP Dictionary","alternateName":"PHP Dictionary","description":"A dictionary of PHP terms, keywords, functions, concepts and jargon.","url":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html","inLanguage":"en","version":"1.1.42","creator":{"@type":"Organization","name":"Exakat","url":"https:\/\/www.exakat.io\/"}},{"@type":"WebSite","@id":"https:\/\/www.exakat.io\/","url":"https:\/\/www.exakat.io\/","name":"Exakat","description":"Smart PHP static analysis","inLanguage":"en-US"},{"@type":"BreadcrumbList","itemListElement":[{"@type":"ListItem","position":1,"name":"The PHP Dictionary","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index.html"},{"@type":"ListItem","position":2,"name":"Index","item":"https:\/\/php-dictionary.readthedocs.io\/en\/latest\/index\/index.html"},{"@type":"ListItem","position":3,"name":"imagick"}]}]}</script>
```php
<?php

    $imagick = new Imagick($imagePath);
    
    $imagick->resizeImage($width, $height, Imagick::FILTER_TRIANGLE , 0);
    
    $width = $imagick->getImageWidth();
    $height = $imagick->getImageHeight();
    
    $newWidth = $width / 2;
    $newHeight = $height / 2;
    
    // crop image to half the middle of the image
    $imagick->cropimage(
        $newWidth,
        $newHeight,
        ($width - $newWidth) / 2,
        ($height - $newHeight) / 2
    );
    
    // resize the picture to bigger size (4 times)
    $imagick->scaleimage(
        $imagick->getImageWidth() * 4,
        $imagick->getImageHeight() * 4
    );
    
    // write the image to disk
    $imagick->writeImage($imagePath.'.2');

?>
```

**[Documentation](https://www.php.net/manual/en/imagick.cropimage.php)**
## See Also

+ [PHP Imagick by Example](https://phpimagick.com/)
+ [Installing Imagick for PHP on AWS EC2: Everything You Need to Know](https://www.jeeviacademy.com/installing-imagick-for-php-on-aws-ec2-everything-you-need-to-know/)

## Composer packages

+ [](https://packagist.org/packages/)

## PHP extensions

+ [imagick/imagick](https://packagist.org/packages/imagick/imagick)

## Related

+ [Graphic Draw (GD)](gd.html)
+ [ImagickException](imagickexception.html)
+ [ImagickPixelException](imagickpixelexception.html)
+ [Portable Network Graphics (PNG)](png.html)
