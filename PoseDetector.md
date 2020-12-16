# Pose
This feature allows you to set restrictions on the position of an object in the frame.
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| C | - | ❌ | ❌ | - | - |

## 1. Modes
### 1.1. Detect
Not implemented
### 1.2. Check
Checks if the center of the object falls within the frames specified by the parameters.
### 1.3. Extract
Not implemented

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "Pose") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) not used in this attributes
*  __Contour__ (bool, default: true) not used in this attributes

### 2.2. Special parameters
*  __x_min__ (double, default: 0) lower axis position limit OX [0-1].
*  __x_max__ (double, default: 1) upper axis position limit OX [0-1].
*  __y_min__ (double, default: 0) lower axis position limit OY [0-1].
*  __y_max__ (double, default: 1) upper axis position limit OY [0-1].

### 2.3. Example
An example of use in conjunction with the [color] (HistColor) attribute. This configuration of the attribute allows detecting only in the lower half of the image.

```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="HistColorOrange" Type="HistColor" Histogram="histograms/Orange.yaml"/>    
    
    <Attribute Name="Lower" Type="Pose" x_min="0" x_max="1" y_min="0.5" y_max="1"/>        

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="OrangeStickerBottom" ID="4">              
        <Attribute Type="Detect">HistColorOrange</Attribute>  
        <Attribute Type="Check">Lower</Attribute>
    </SimpleObject>
    
</SimpleObjectBase>
```
![pose negative example](images/ExamplesAttributes/Pose1.png "pose negative attribute example")
![pose positive example](images/ExamplesAttributes/Pose2.png "pose positive attribute example")




