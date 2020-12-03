# Hough Attribute 
An attribute that implements recognition by the Hough transform. At the moment recognition of [line](https://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/hough_lines/hough_lines.html) and [circle](https://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/hough_circle/hough_circle.html).
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | - | ❌ | ❌ | ❌ | - |

## 1. Modes
### 1.1. Detect
Finds areas with lines or circles.
### 1.2. Check
Not implemented
### 1.3. Extract
Not implemented

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "Hough") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) not used in that attribute
*  __Contour__ (bool, default: true) not used in that attribute
### 2.2. Special parameters
*  __HoughType__ (int, default: 0) Hough transform type, 0 for circles and 1 for lines.
*  __dp__ (double, default: 1) Special settings for circle recognition. See below.
*  __md__ (double, default: 10) Special settings for circle recognition. See below.
*  __p1__ (double, default: 200) Special settings for circle recognition. See below.
*  __p2__ (double, default: 100) Special settings for circle recognition. See below.
*  __mr__ (double, default: 0) Special settings for circle recognition. See below.
*  __Mr__ (double, default: 0) Special settings for circle recognition. See below.

To obtain special parameters for circle recognition, it is recommended to use the utility [hough_circle_params_collector](hough_circle_params_collector).
### 2.3. Example
```xml
<AttributeLib>

    <Attribute Name="HoughCircle" Type="Hough" HoughType="0" dp="1" md="10" p1="142" p2="30" mr="0" Mr="0"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="Circle" ID="20">              
        <Attribute Type="Detect">HoughCircle</Attribute>            
    </SimpleObject>  
    
</SimpleObjectBase>
```
![hough good example](images/ExamplesAttributes/Hough1.png "hough good example")
![hough bad example](images/ExamplesAttributes/Hough2.png "hough bad example")

Unfortunately, the Hough transform is difficult to tweak so that it does not give false positives.
### 2.4. Parameter extraction utilities
 - [Circle parameter extraction utility](hough_circle_params_collector)
