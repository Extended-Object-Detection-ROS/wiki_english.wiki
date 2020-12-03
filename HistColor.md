# Histogram Color 
An attribute that allows you to identify an object by color using histogram filtering. The theory of histogram filtering can be viewed [here](https://docs.opencv.org/master/d1/db7/tutorial_py_histogram_begins.html) and [here](https://docs.opencv.org/3.4/d8/dbc/ tutorial_histogram_calculation.html).
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| DC | C | ❌ | ❌ | ✔ | - |

## 1. Modes
### 1.1. Detect
Searches for connected regions of the specified color.
### 1.2. Check
Checks if the specified percentage of object pixels meet the specified parameters.
### 1.3. Extract
Not implemented


## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "HistColor") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) acceptable detection accuracy, used in Check mode.
*  __Contour__ (bool, default: true) Returns the contour of the attribute if true.
### 2.2. Special parameters
*  __Histogram__ (must be provided) Path to .yaml file with histogram. If the path starts with '/', then it is considered global, if not, then local from the location of the object base.

### 2.3. Example
```xml
<AttributeLib>
    
    <Attribute Name="HistColorPink" Type="HistColor" Histogram="histograms/Pink.yaml"/>

</AttributeLib>

<SimpleObjectBase>    
    
    <SimpleObject Name="PinkSticker" ID="2">              
        <Attribute Type="Detect">HistColorPink</Attribute>            
    </SimpleObject>  
    
</SimpleObjectBase>
```
![hist color example](images/ExamplesAttributes/HistColor.png "Hist color example")

As you can see, with color filtering, there may be small areas that match the color and the specified parameters. To filter them out, it is recommended to use [size attribute on the image](SizeAttribute)
### 2.4. Parameter extraction utilities
 - [Retrieving parameters using the color dot method](hist_color_params_collector_point)
 - [Retrieving parameters by specifying the contour](hist_color_params_collector_contour)


