# LogicNot
A pseudo-feature to indicate that another feature should not be performed in a given area.
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| DС | Inherited | -| -| -| -|
## 1. Modes
### 1.1. Detect
If no object is found, the detector will return the entire image area.
### 1.2. Check
Checks that the region does not match the attribute.
### 1.3. Extract
Not implemented

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "LogicNot") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) not used in this attribute
*  __Contour__ (bool, default: true) not used in this attribute
### 2.2. Special parameters
*  __A__ (string, must be set) The attribute to deny, must be declared in the AttributeLib tag above this one.


### 2.3. Example
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    <Attribute Name="HistDarkRed" Type="HistColor" Histogram="histograms/DarkRed.yaml" Probability="0.4"/>       
    
    <Attribute Name="NotRed" Type="LogicNot" A="HistDarkRed"/>
    
</AttributeLib>

<SimpleObjectBase>  

    <SimpleObject Name="NotRedCup" ID="63" Probability="0.5" Mode="Soft">                   
        <Attribute Type="Detect">CupDnn</Attribute>        
        <Attribute Type="Check">NotRed</Attribute>        
    </SimpleObject>            
    
</SimpleObjectBase>
```
![logic not example](images/ExamplesAttributes/LogicNot.png)
As you can see, using this attribute, only a white cup was recognized. An example of the second cup is taken [from here](LogicAndDetector#23-Example), and shows that the CNN detector has triggered.