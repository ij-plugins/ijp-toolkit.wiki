Those filters interpret an image stack as a 3D image.
* **[Connected Threshold Grower]** - region growing segmentation
* **Auto Crop 3D** - Auto volume cropping to a region that contains non-zero pixels
* **Morphological Dilate 3D** - grey level dilation (max)
* **Morphological Erode 3D** - grey level erosion (min)
* **Median 3D** - correctly processes all pixes including borders

Plugins install under `Plugins > 3D Toolkit` menu.

[Connected Threshold Grower]: Connected-Threshold-Grower