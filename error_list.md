# Description of errors and warnings
This section lists some of the errors that the system reports to the user, as well as their descriptions and solutions.
## 
```
No camera intrinsic are provided, or camera frame_id is not set.
```
__Reason: __ The topic with [camera parameters](http://docs.ros.org/en/api/sensor_msgs/html/msg/CameraInfo.html) is not specified. Or, in this topic, the frame_id field is empty. Sometimes this message may appear due to the fact that the topic with parameters lags behind the main topic of the camera, for example, when playing a bag file.

__Consequences: __ If this message appears multiple times, recognition will not be performed.

__ Solution: __ Single occurrences of this message can be ignored. In case of multiple, it is required to provide a topic with camera parameters.


##
```
Missed desired detection rate of __, actually loop takes __.
```
__Reason: __ The period of work requested from the system cannot be reached.

__Consequences: __ Messages with objects will be published less frequently than requested.

__Solution:__
1. Decrease the _videoProcessUpdateRate_ parameter to [extended_object_detection_node](extended_object_detection_node).
2. Reduce the number of objects for recognition.
3. Disable drawing of objects and publication of markers.

## 
```
There are no attribute with name __! 
```
And
```
Can't find attribute __ in base needed for Logic__ attribute!
```
__Reason: __ A simple object or other attribute cannot find an attribute with the specified name in the configuration file. In this case, either a typo in the name, or an attribute\object refers to a attribute that is ignored in this version (for example, DNN in OpenCV 3.2 or QR_Zbar without the corresponding library installed).

__Consequences: __ This attribute will not be added to objects, which will change the expected recognition result.

__ Solution: __ Correct typos in the configuration file, remove unsupported attributes from the file.


## 
```
Warning: some simple_objects in base have same ID.
```
__Reason: __ Several simple objects have the same identifier.

__Consequences: __ Objects with matching identifiers will not be detected after the first one.

__ Solution: __ Correct the matching identifiers in the configuration file.
## 
```
Depth image is not provided for DepthAttribute!
```
__Reason: __ An object with the [Depth](DepthAttribute) attribute is present in the database, but [node](extended_object_detection_node) was launched without subscribing to a depth camera.

__Consequences: __ 3D localization will not be performed for an object with this feature.

__Solution: __ Remove Depth tags from the configuration file if the work is done without a depth camera. Connect a depth camera if you plan to use it.