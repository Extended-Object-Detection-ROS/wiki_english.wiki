# FaceDlib
Face detection and identification attribute. [Dlib](http://dlib.net/) is used and its [install](dlib_install) is required.
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| DE | DE | ❌ | ❌ | ❌ | <Attribute_name>:face_label |
## 1. Modes
### 1.1. Detect
Defines faces in an image using dlib. If a base with faces, a form prefix and an identification model are provided, then it is immediately able to perform face identification.
### 1.2. Check
Not implemented.
### 1.3. Extract
Compares the detected face with the provided base of faces, finding the most similar face, the distance between vectors of which is less than _1-Probability_. Identification is available in a separate mode if you need to use another face detector.

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) unique attribute name
*  __Type__ (string, must be "FaceDlib") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) acceptable identification accuracy, a label will be assigned to the detected face only if the distance between it and the face from the base is less than _1-Probability_. If the attribute is used only as a detector, then it is not used
*  __Contour__ (bool, default: true) Not used in that attribute
### 2.2. Special parameters
_If you plan to use the feature only in the face detection mode, then the parameters below are not required_

_If any of the parameters below begins with a /, then the path is considered global, if not, then relative to the directory with the configuration file_
*  __base_dir_path__ (string, default: "") Path to directory with faces. Files in the directory must be in .jpeg, .jpg, .png format. The filename will match the returned label. If the detector detects more than one face on the image in the database, they are not added to the database. At the start of the node, a set of vectors encoding faces is created, this can be a lengthy operation, therefore it is recommended to use the utility and prepare a file in advance, already with encoded faces, which can be passed to the attribute by the _base_file_path_ parameter.
*  __base_file_path__ (string, default: "") The path to the file, already with calculated face vectors. If the path to the file and to the directory is passed, then the file is used. You can create a file using the [face_dlib_descriptors_extractor](face_dlib_descriptors_extractor) utility.
*  __sp_path__ (string, default: "") The path to the face shape predictor, used to "normalize" the face. Can be downloaded from the dlib website [http://dlib.net/files/shape_predictor_5_face_landmarks.dat.bz2](http://dlib.net/files/shape_predictor_5_face_landmarks.dat.bz2) and unziped to the desired folder.
*  __net_path__ (string, default: "") The path to the trained face recognition model can be downloaded from the dlib website [http://dlib.net/files/dlib_face_recognition_resnet_model_v1.dat.bz2](http://dlib.net/files/dlib_face_recognition_resnet_model_v1.dat.bz2) and unziped to the desired folder.

### 2.3. Examples
Below are shown two variants of the attribute operation, independent and with the [Haar Cascade](HaarCascade) as a face detector.
```xml
<?xml version="1.0" ?>

<AttributeLib>
    <Attribute Name="HaarFace" Type="HaarCascade" Cascade="cascades/mallick_haarcascade_frontalface_default.xml"/>

    <Attribute Name="DlibFace" Type="FaceDlib" Probability="0.4" base_file_path="face_recognition/base_faces.db" base_dir_path="face_recognition/base_faces/" sp_path="face_recognition/shape_predictor_5_face_landmarks.dat" net_path="face_recognition/dlib_face_recognition_resnet_model_v1.dat"/>
    
</AttributeLib>

<SimpleObjectBase>       
    
    <SimpleObject Name="FaceRecognition1" ID="12">                      
        <Attribute Type="Detect">DlibFace</Attribute>        
    </SimpleObject>
    
    <SimpleObject Name="FaceRecognition2" ID="13">              
        <Attribute Type="Detect">HaarFace</Attribute>        
        <Attribute Type="Extract">DlibFace</Attribute>            
    </SimpleObject>
    
</SimpleObjectBase>

```
![Face dlib example](images/ExamplesAttributes/FaceDlib1.png "Face dlib example")
![Face dlib example](images/ExamplesAttributes/FaceDlib2.png "Face dlib example")
As you can observe, the attribute finds and recognizes face. In the case when there is no suitable person with the specified threshold, then the label Unknown is added and the contribution (score) of the attribute becomes 0.
The base image with the name __Moscowsky.jpg__ was used as a reference, which was submitted with the faces of 8 other people.

<img src="images/ExamplesAttributes/FaceDlibMoscowsky.jpg" width="500">

## 3. Parameter extraction utilities
 - [Utility to extract vectors encoding faces](face_dlib_descriptors_extractor)
