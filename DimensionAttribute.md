# Dimension
Indicator for checking the aspect ratio of the object.
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| C | - | ❌ | ❌ | ❌ | - |
## 1. Modes
### 1.1. Detect
Not implemeted
### 1.2. Проверка (Check)
Check if the ratio of the width and height of the object belongs to the range _minRatio_ ~ _maxRatio_.
### 1.3. Извлечение (Extract)
Not implemeted

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "Dimension") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) not used in that attibute
*  __Contour__ (bool, default: true) not used in that attibute
### 2.2. Special parameters
*  _minRatio_ (double, default: 1.0) lower threshold of the width-to-height ratio
*  _maxRatio_ (double, default: 1.0) upper threshold of width-to-height ratio

### 2.3. Example
Below is an example of using this feature together with a color feature. Note that the detection is performed in a soft mode, which allows you to identify the second object as well, but with a confidence factor of 0.5.
```xml
<AttributeLib>
    
    <Attribute Name="HistColorBrightYellow" Type="HistColor" Histogram="histograms/BrightYellow.yaml"/>    
    
    <Attribute Name="Square" Type="Dimension" minRatio="0.9" maxRatio="1.1"/>

</AttributeLib>

<SimpleObjectBase>  
    
    <SimpleObject Name="YellowStickerSquared" ID="3" Mode="Soft" Probability="0.5">              
        <Attribute Type="Detect">HistColorBrightYellow</Attribute>
        <Attribute Type="Check">Square</Attribute>            
    </SimpleObject>  

</SimpleObjectBase>

```
![dimention example](images/ExamplesAttributes/Dimention.png "Dimention example")

