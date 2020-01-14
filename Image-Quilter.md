 
The **Image Quilter** plugin to perform texture synthesis using the [image quilting algorithm] of Efros and Freeman.

The plugin is largely based on the [code developed by Nick Vavra](http://pages.cs.wisc.edu/~vavra/cs766/). The original code was ported to use ImageJ for image representation and processing, support was added for ImageJ color and gray level images, some of the processing was optimized to achieve faster performance.

The Image Quilting plugins is available form ImageJ menu `Plugins > Graphics > Image Quilter ...`, a brief description is available under `Help > About Plugins > About: Image Quilter ...`.

Image Quilter plugin works with RGB and and all gray level images (8 bit, 16 bit, and 32 bit). Quilting process is controlled by following options:

![Image Quilter Options](images/texturesynthesis/graphics/snapshot_options_1.4.png)

* **Output width** - desired width of the output image, actual width may be slightly smaller, depending on patch size.

* **Output height** - desired height of the output image, actual height may be slightly smaller, depending on patch size.

* **Patch size** - width and height of a patch used for quilting.

* **Patch overlap** - amount of overlap between patches when matching.

* **Allow horizontal paths** - enable improved matching by weighted paths.

* **Patch cost weight** - weight used for improved matching.

The Image Quilter plugin show progress while processing:

![Image Quilter Preview](images/texturesynthesis/graphics/snapshot_preview_161.png)

### Examples

#### Color Texture
Here are some typical examples of texture synthesis. 36 by 36 patches of the sample texture (small left image) are quilted to create larger images with the same texture. The patches are matched using 6 pixel overlap.

| ![ex](images/texturesynthesis/S15_m.jpg) | ![ex](images/texturesynthesis/S15_m_36_6_0.1.jpg) |
|---|---|
| ![ex](images/texturesynthesis/S30_m.jpg) | ![ex](images/texturesynthesis/S30_m_36_6_0.1.jpg) |

#### Blobs Texture

Here is example of creating `blobs` texture. The original is one of ImageJ sample images (File > Open Samples > Blobs). The original blobs image size is 256x254.

![blobs](images/texturesynthesis/blobs.gif)

A new 516x516 image is created by stitching 36x36 patches of the blobs image with 6 pixel overlap.

![blobs texture](images/texturesynthesis/blobs_64_12.jpg)

[image quilting algorithm]: http://www.cs.berkeley.edu/%7Eefros/research/quilting.html
