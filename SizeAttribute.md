# Size 
This attribute checks if the object meets the size parameters in the image.
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| - | C | ❌ | ❌ | ❌ | - |
## 1. Modes
### 1.1. Detect
Not implemented
### 1.2. Check
Checks that the object's area is greater than (_MinAreaPc_ * image area) and less than (_MaxAreaPc_ * image area).
### 1.3. Extract
Not implemented

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "Size") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) not used for this aatibute
*  __Contour__ (bool, default: true) not used for this aatibute
### 2.2. Special parameters
*  __MinAreaPc__ (default: 0) The minimum threshold in percents for the ratio of object area to image area.
*  __MaxAreaPc__ (default: 100) The maximum threshold in percents for the ratio of object area to image area.

### 2.3. Example
The example also contains a description of the [color detection](HistColor) attribute, since the size attribute should be paired with attribute in the detection mode.

```xml
<AttributeLib>
    
    <Attribute Name="HistColorPink" Type="HistColor" Histogram="histograms/Pink.yaml"/>
    
    <Attribute Name="NotFractal" Type="Size" MinAreaPc="0.5" MaxAreaPc="100"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="PinkSticker" ID="2">              
        <Attribute Type="Detect">HistColorPink</Attribute>  
        <Attribute Type="Check">NotFractal</Attribute>
    </SimpleObject>  
    
</SimpleObjectBase>
```
![size example](images/ExamplesAttributes/Size.png "size example")

In the [example](HistColor#23-Example) of the histogram filtering attribute, you can see that without the size attribute, unwanted noises are present in the image.


