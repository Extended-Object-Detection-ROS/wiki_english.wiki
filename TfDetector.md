# TensorFlow Attribute 
This attribute uses the API of the [TensorFlow] (https://www.tensorflow.org/) library to find an object using the method of convolutional neural networks.
To use this attribute, you need to install Tensorflow for use in C++ applications. ** However, it is recommended to use the [DnnAttribute](DnnAttribute) attribute instead of this attribute, which also allows using convolutional neural networks, including those trained using Tensorflow **
## 1. Modes
### 1.1. Detect
Returns areas with objects, recognized by CNN, and having a probability not lower than _Probability_.
### 1.2. Check)
Not implemented
### 1.3. Extract
Not implemented

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "Tensorflow") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) acceptable detection accuracy, used in Detect mode.
*  __Contour__ (bool, default: true) not used in this attribute

### 1.2. Special parameters
*  __graph__ (string, must be provided) File path frozen_inference_graph.pb file of CNN. Working ones can be downloaded [from here](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf1_detection_zoo.md) and [from here](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md). If the path starts with '/', then it is considered global, if not, then local from the location of the object base.
*  __labels__ (string, must be provided) Path to the labels file (usually .pbtxt extensions). For the networks above, the labels can be downloaded [from here](https://github.com/tensorflow/models/tree/master/research/object_detection/data). If the path starts with '/', then it is considered global, if not, then local from the location of the object base. ** In this version, labels are not used, but they are needed to determine the id of objects of interest. **
*  __obj_id__ (int, must be provided) Object identifier for recognition, if -1 then all network objects are returned.
### 1.3. Example
```xml
<Attribute Name="Cup" Type="TensorFlow" obj_id="47" graph="ssd_mobilenet_v1_coco_2018_01_28/frozen_inference_graph.pb" labels="ssd_mobilenet_v1_coco_2018_01_28/mscoco_label_map.pbtxt"/>
```


