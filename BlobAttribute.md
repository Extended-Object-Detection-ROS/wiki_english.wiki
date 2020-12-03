# Blobs
Sign that detects blobs by [OpenCV](https://docs.opencv.org/4.2.0/d0/d7a/classcv_1_1SimpleBlobDetector.html).
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | -| ❌ | ❌ | ❌ | - |
## 1. Modes
### 1.1. Detect
Detects blobs with specified parameters.
### 1.2. Check
Not implemented
### 1.3. Extract
Not implemented

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "Blob") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) not used in this attribute
*  __Contour__ (bool, default: true) not used in this attribute
### 2.2. Special parameters
*  __minThreshold__ (int, default: 10) The lower threshold of saturation between spots.
*  __maxThreshold__ (int, default: 200) The upper threshold of saturation between spots.
*  __blobColor__ (int, default: 0) Can be 0 or 255. 0 - for dark spots, 255 - for light spots.
*  __minArea__ (int, default: 1500) Minimum blob size.
*  __minCircularity__ (double, default: 0.1) The minimum threshold for the smoothness of the contour.
*  __minConvexity__ (double, default: 0.87) The minimum threshold of "raggedness" of the contour.
*  __minInertiaRatio__ (double, default: 0.01) The minimum threshold of inertia.

A good description of the parameters is given in this [article](https://www.learnopencv.com/blob-detection-using-opencv-python-c/), below is a picture from it.
<img src="https://www.learnopencv.com/wp-content/uploads/2015/02/BlobTest.jpg">


### 2.3. Example
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="MyBlobAttribute" Type="Blob" minThreshold="54" maxThreshold="125" blobColor="0" minArea="1500" minCircularity="0.03" minConvexity="0.64" minInertiaRatio="0.00"/>
    
</AttributeLib>

<SimpleObjectBase> 
    
    <SimpleObject Name="BlobPingui" ID="80">                   
        <Attribute Type="Detect">MyBlobAttribute</Attribute>        
    </SimpleObject>    
    
</SimpleObjectBase>
```
![blob attribute examples](images/ExamplesAttributes/Blob.png)
### 2.4. Parameter Definition Utility
  - For a selection of the best parameters for online video, it is recommended to use the [utility](blob_params_collector) attached to the package.



