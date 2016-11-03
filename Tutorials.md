There are many paths to take in processing data sets, depending on your end goal and available data

# Full Metadata

Building a Voxel World and Visualizing given images and KRT Cameras. This tutorial will use the Downtown Providence data ([images](https://vsi-ri.com/data/downtown_providence.zip) and [cameras](https://vsi-ri.com/data/downtown_providence_cameras.zip)).

1. [Image Upload](Image-Upload-Tutorial)
1. [Viewing Images and Visualizing Cameras](Viewing-Images-Tutorial) (Optional)
1. [Building a Voxel World](Build-Voxel-World-Tutorial)
1. [Improving voxel world model](Filter-Voxel-World-Tutorial) (Optional)
1. [Ordering a Point Cloud](Order-Point-Cloud-Tutorial)
1. [Viewing a Point Cloud](Point-Cloud-Viewer-Tutorial) (Optional)
1. [Error Analysis](Error-Analysis-Tutorial) (Optional)
1. [Download data](Download) (Optional)

# Building a world with partial metadata (GPS Only)

Most metadata formats supported do not have accurate enough orientation information to successfully build a 3D model without adjusting the cameras. In order to accomplish this, an SFM algorithm is used to accurately register the cameras. Available GPS data is used to georegister the model, but the orientations are initialized to a nadir view.

This tutorial can also use the Downtown Providence data ([images](https://vsi-ri.com/data/downtown_providence.zip) and [cameras](https://vsi-ri.com/data/downtown_providence_cameras.zip)), and just reregister the cameras by running SFM. 

1. [Image Upload](Image-Upload-Tutorial)
1. [Ordering SFM](Order-Sfm-Tutorial)
1. [Viewing Images and Visualizing Cameras](Viewing-Images-Tutorial) (Optional)
1. [Building a Voxel World](Build-Voxel-World-Tutorial)
1. [Improving voxel world model](Filter-Voxel-World-Tutorial) (Optional)
1. [Ordering a Point Cloud](Order-Point-Cloud-Tutorial)
1. [Viewing a Point Cloud](Point-Cloud-Viewer-Tutorial) (Optional)
1. [Error Analysis](Error-Analysis-Tutorial) (Optional)
1. [Download data](Download) (Optional)

# No Metadata

When there is no metadata or the metadata is no good, there are other techniques to georegister a model using control points (such as survey points) and tie points to triangulate the model and reposition the camera models. This tutorial will walk you through this. The Downtown Providence data ([images](https://vsi-ri.com/data/downtown_providence.zip)) can be used for this, with no cameras needed.

1. [No Metadata Example](No-Metadata-Tutorial)