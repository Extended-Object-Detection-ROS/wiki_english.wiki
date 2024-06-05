# DummyHumanPoseDetector
Hard-coded human poses based on keypoint detection.

| Modes | Accuracy assessment | 3D-translation | 3D-rotation | Contour extraction | Additional info | Keypoints-labels |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| E | - | ❌ | ❌ | ❌ | <Attribute_name>:left_raised, <Attribute_name>:right_raised |  |


Now can detect left and right hands raised. Puts that info to the `extracted_info` field.


## 1. Modes
### 1.1. Detect
Not implemented
### 1.2. Check
Not implemented
### 1.3. Extract
Checks pose

## 2. XML-description
### 2.1. Common parameters
*  __Name__ (string, must be set) attribute unique name
*  __Type__ (string, must be "DummyHumanPose") attribute type
*  __Weight__ (double, default: 1) attribute weight
*  __Probability__ (double, default: 0.75) acceptable detection accuracy, used in Detect mode.
*  __Contour__ (bool, default: true) Returns the contour of the attribute if true.
### 2.2. Special parameters
Not yet

### 2.3. Example
```xml
<?xml version="1.0" ?>

```


