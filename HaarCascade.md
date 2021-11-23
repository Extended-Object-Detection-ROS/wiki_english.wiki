# Haar Cascade
This attribute implements recognition by Haar [cascades](https://docs.opencv.org/3.4/db/d28/tutorial_cascade_classifier.html). OpenCV contains a number of already trained [cascades](https://github.com/opencv/opencv/tree/master/data/haarcascades), and also provides utilities to [train](https://docs.opencv.org/master/dc/d88/tutorial_traincascade.html) them.
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | - | ❌ | ❌ | ❌ | - |
## 1. Modes
### 1.1. Detect
Finds areas identified with Haar cascades.
### 1.2. Проверка (Check)
Not implemented
### 1.3. Извлечение (Extract)
Not implemented

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "HaarCascade") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) not used in this attribute
*  __Contour__ (bool, default: true) not used in this attribute
### 2.2. Special parameters
*  __Cascade__ (must be provided) The path to the XML file containing the cascade. If the path starts with '/', then it is considered global, if not, then local from the location of the object base.
* __min_size__ (int, default = 30) minimal size of detected cascade
### 2.3. Example

```xml
<AttributeLib>
    
    <Attribute Name="HaarFace" Type="HaarCascade" Cascade="cascades/haarcascade_frontalcatface_extended.xml"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="Face" ID="10">              
        <Attribute Type="Detect">HaarFace</Attribute>            
    </SimpleObject>  
    
</SimpleObjectBase>
```
![haar example](images/ExamplesAttributes/Haar.png "haar example")

