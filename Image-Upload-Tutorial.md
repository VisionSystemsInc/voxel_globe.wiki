## Creating New Upload Session

Selecting “Upload” will take you to the upload session page, where you can start a new upload (Start New Upload).

[[images/Screenshot from 2016-10-27 19-17-53.png]]

To start a new upload, enter a name in the "New Session Name" box and choose the upload type, Image. There are type category  types you must pick for for Image Uploads, the Metadata Type and the Payload Type.

### Payload Types

The payload type refers to the image formats. Currently, two formats are supported. 
- Columbus Large Image Format ([CLIF](https://www.sdms.afrl.af.mil/index.php?collection=clif2007))
- Image Sequence - Which can be thought of just a bunch of images, any images supported by [tifffile](http://www.lfd.uci.edu/~gohlke/code/tifffile.py.html), [Pillow](http://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html), and [GDAL](http://www.gdal.org/formats_list.html), (in that order)

### Metadata Types

The Metadata is the additional information that you have describing the images. This can be anything from the header of images to an additional file, or additional files per image
-No Metadata - You have no additional information
-[VXL KRT Perspective Cameras (single file per image)](vxl-krt-format)
-[CLIF Format Metadata (single file per image)](clif-metadata-format)
-[Arducopter GPS Metadata (single file)](arducopter-metadata-format)
-[AngelFire Metadata (single file per image)](angelfire-metadata-format)

For this tutorial, choose `VXL KRT` and `Image Sequence`, and name the session `Providence`

Click "Start New Upload" to start the upload session

## Uploading files

[[images/Screenshot from 2016-10-27 19-36-15.png]]


