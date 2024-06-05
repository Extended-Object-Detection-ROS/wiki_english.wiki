# TorchYOLOv7KeypointAttribute 
This attributes uses [YOLOv7](https://github.com/WongKinYiu/yolov7) keypoint models for object detection. [Libtorch](https://pytorch.org/cppdocs/installing.html) is used for detecting and have to be [installed](Libtorch_install).
| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info |
| ------ | ------ | ------ | ------ | ------ | ------ |
| D | D | ❌ | ❌ | ❌ | <Attribute_name>:class_id, <Attribute_name>:class_label |
## 1. Modes
### 1.1. Detect
Returns areas with objects recognized by YOLOv7 and having a probability not lower than _Probability_. And also extracts keypoints from it.
### 1.2. Check
Not implemented
### 1.3. Extract
Not implemented

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "TorchYOLOv7Kpt") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) acceptable detection accuracy, used in Detect mode.
*  __Contour__ (bool, default: true) Returns the contour of the attribute if true.
### 2.2. Special parameters
* __model_path__ (string, must be set) The path to the weight `.pt` file, which must be exported from pytorch (see below).
* __input_size__ (int, default: 640) Width and height for CNN input, for most YOLOv7 models is 640.
* __labels__ (list if strings, default: none) if provided adds labels to info and visualization.
* __num_class__ (int, default: 1) Number of classes
* __num_points__ (int, default: 17) Number of keypoints
* __force_cuda__ (int: default: 0) if not 0, tries to run on CUDA (needs proper installation of it)

### 2.3. Example
```xml
<?xml version="1.0" ?>

<AttributeLib>
    
    
   <Attribute Name="torch_kpt" Type="torchyolov7kpt" model_path="/home/anton/Projects/yolov7/yolov7-w6-pose.torchscript.pt" input_size="640" num_class="1" Probability="0.4">
        <Filter Type="NMS" threshold="0.5"/>
    </Attribute>
</AttributeLib>

<SimpleObjectBase>  
    
     <SimpleObject Name="person_keypoints" ID="0"  Probability="0.2">
        <Attribute Type="Detect">torch_kpt</Attribute>                            
    </SimpleObject>
    
</SimpleObjectBase>
```
### 3. Exporting weight for model
Use `export.py` script from original [repository](https://github.com/WongKinYiu/yolov7#export) like:
```bash
python export.py --weights yolov7-w6-pose.pt --grid
```
This will create file `yolov7-w6-pose.torchscript.pt` that can be used.

