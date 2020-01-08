3D I/O
-----

Plugins for reading and writing in 3D formats:

* __MetaImage Reader__ - reads from MetaImage format used by [ITK].
* __MetaImage Writer__ - writes a 2D image or a 3D stack to MetaImage format used by [ITK]. 
  - Option __Save in single file__ indicates whether the image should be saved in a single file (extension *.mha) or the header and the image data should be saved in separate files (with extensions *.mhd and *.raw respectively.)
* __VTK Reader__ - reads format used by [VTK].
* __VTK Writer__ - writes a 2D image or a 3D stack in format used by [VTK].
* __Export as STL__ - interprets intensity in 2D image as height and writes the height surface in [STL format]. 
  - Data can be saved either in `binary` or `ascii` (text) format. Binary format produces much smaller files. 
  - Option __Save sides__ enables generation of the mesh for sides and the bottom.
  
Plugins install under `Plugins > 3D IO` menu.

[ITK]: https://itk.org/
[VTK]: https://vtk.org/
[STL format]: https://en.wikipedia.org/wiki/STL_(file_format)
