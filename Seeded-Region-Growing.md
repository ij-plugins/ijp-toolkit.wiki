Seeded Region Growing
---------------------

Seeded region growing algorithm is based on article by Rolf Adams and Leanne Bischof, "Seeded Region Growing", _IEEE Transactions on Pattern Analysis and Machine Intelligence_, vol. 16, no. 6, June 1994. The algorithm assumes that seeds for objects and the background be provided. Seeds are used to compute initial mean gray level for each region. Regions are grown from those seeds. The condition of growth is difference of a gray level of a candidate pixel and mean grey level intensity of a neighboring region. At each step of the algorithm, a candidate with a smallest difference to some neighboring region is added to that region and all neighboring points of that that are not yet assigned to any region are added to candidate list.

### Tutorials
[Seeded Region Growing Segmentation](images/segmentation/Howto-Seeded-Region-Growing-Segmentation.pdf) by Prof. Dr. [Karl-Heinz Kunzelmann](http://www.kunzelmann.de/).

### API
Seeded Region Growing (SRG) in API Documentation [![Scaladoc](http://javadoc-badge.appspot.com/net.sf.ij-plugins/ijp-toolkit_2.13.svg?label=scaladoc)](http://javadoc-badge.appspot.com/net.sf.ij-plugins/ijp-toolkit_2.13).
