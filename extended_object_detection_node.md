# extended_object_detection_node
Package main node provides ROS-interface.

## 1. ROS-interface
### 1.1. Subscribed topics
 - _camera/image_raw_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Input RGB-image.
 - _camera/info_ ([sensor_msgs/CameraInfo](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CameraInfo.html)) Camera calibration params.
 - _depth/image_raw_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Input depth map, subscribes only if param _subscribeDepth_ is true.
 - _depth/info_ ([sensor_msgs/CameraInfo](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/CameraInfo.html)) Camera calibration params of depth camera, subscribes only if _subscribeDepth_ is true.
### 1.2. Published topics
 - _~simple_objects_ ([object_and_scene_detection/SimpleObjectArray](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_msg#7-simpleobjectarray)) detected Simple Objects info.
 - _~complex_objects_ ([object_and_scene_detection/ComplexObjectArray](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_msg#8-complexobjectarray)) detected Complex Objects info.
 - _~detected_image_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) Input image with detection result, publishes only if _publishImage_ param is true.
 - _~simple_objects_markers_ ([visualization_msgs/MarkerArray](http://docs.ros.org/melodic/api/visualization_msgs/html/msg/MarkerArray.html)) Markers of detected Simple Objects for rviz. Publishes only if _publishMarkers_ parameter is true.
 - _~complex_objects_markers_ ([visualization_msgs/MarkerArray](http://docs.ros.org/melodic/api/visualization_msgs/html/msg/MarkerArray.html)) Markers of detected Complex Objects for rviz. Publishes only if _publishMarkers_ parameter is true.
### 1.3. Services
 - _~set_simple_objects_ ([extended_object_detection/SetSimpleObjects](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_srv#1-setsimpleobjects)) Allows to remove/add Simple Objects from the list of recognized objects during the node running.
 - _~set_complex_objects_ ([extended_object_detection/SetSimpleObjects](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_srv#1-setsimpleobjects)) Allows to remove/add Complex Objects from the list of recognized objects during the node running.
### 1.4. Parameters
 - _~objectBasePath_ (string, default: none) **Must be provided**. Path to XML-file of object base (also know as config file).
 - _~screenOutput_ (bool, default: true) If true, then the image with the recognition results will be displayed in a separate window.
 - _~publishImage_ (bool, default: true) If true, then the image with the recognition results will be published in the _~detected_image_ topic.
 - _~videoProcessUpdateRate_ (double, default: 10) Desired processing speed of incoming images in hertz.
 - _~subscribeDepth_ (bool, default: false) If true,then the node will subscribe to depth camera topics, images from which can be transferred to Attributes.
 - _~publishMarkers_ (bool, default: false) If true, then the node will publish MarkerArray for rviz.
 - _~visualizationTypes_ (list of strings, default: ["arrows", "rects", "axis", "main_text", "extracted_info", "contour"]) Types of markers to add to the topic _~simple_objects_markers_. Read more about types below.
 - _~maxContourPoints_ (int, defualt: 10) If it is not equal to -1, then contours with the number of points exceeding this parameter will not be added to messages published by the node.
 - _~selectedOnStartSimple_ (list of ints, default: empty) If empty, then all Simple Objects specified in the database will be recognized. If the first element is -1, then none will be recognized, otherwise only Simple Objects with the specified identifiers will be recognized.
 - _~selectedOnStartComplex_ (list of ints, default: empty) If empty, then all Complex Objects specified in the database will be recognized. If the first element is -1, then none will be recognized, otherwise only Complex Objects with the specified identifiers will be recognized. 
 - _~rotate_image_180_ (bool, default: false) If true, then flips the input image 180 degrees.

## 2. Visualization
### 2.1. Image
Simple objects detection:
![detection Simple Objects](images/MainNode/ExampleDetectedImage.png "detection Simple Objects")
The following information is available for recognized Simple Objects in the image:
1. Bounding rect
2. Text info (from up to bottom)
 - ID of the object in the object base, the name of the object in the object base and the total confidence coefficient, indicated in square brackets
 - The list of Attributes of this object, including: attribute mode ("+" - recognition, "-" - check, ">" - extract - [see the section Recognizing Simple Objects] (simpleobject_detection)), attribute name, attribute confidence factor in square brackets, numerical extra extracted information in curly brackets*, text extra extracted information in round brackets*.
3. Object contour, if at least one of the features supports its extraction.

All elements drawn with green color.

\* \- only for those indications that provide such information.

Recognition of simple objects with [tracking](Tracking) enabled:
![detection Simple Objects tracking](images/MainNode/ExampleDetectedImageTracking.png "detection Simple Objects tracking")

The following information is available:
  - When using tracking, the track identifier is added to the object text after the confidence factor in round brackets.
  - When an object is recognized using a tracker, not a detector, then the color of all elements changes from green to yellow. When the object is lost, it turns red.
  - A curve is added indicating the movement history of this object.
  - In case of recognition by the tracker, no attributes in detection mode are indicated. Instead, the type of tracker and its confidence factor are indicated.

When recognizing Complex Objects:
![detection complex objects](images/MainNode/ExampleDetectedComplex.png "detection complex objects")

The following information is available:
1. The bounding rectangle of a Complex Object (can match one of the Simple Objects)
2. The main text of a Complex Object, its ID and name, placed above the frame of a Complex Object
3. For each Simple Object:
   - Its bounding rectangle
   - Inner name of Simple Object in Complex (see section [Complex Objects](complexobject_detection)) and own name of Simple Object

All elements are colored cyan. All elements of Complex Objects are drawn on top of Simple Objects

### 2.2. Rviz markers
Marker types for drawing can be configured with the parameter _visualization_types_.
 - _arrows_ - draws an translation from the camera frame to the center of the object's bounding rectangle.
 - _rects_ - draws a bounding rectangle in 3D coordinates.
 - _axis_ - in the center of the bounding rectangle, draws the axes that indicate the rotation of the object.
 - _main_text_ - places basic information about the object above the bounding box. Contains ID, name and confidence factor.
 - _extracted_info_ - places additional information between the main text and the framing rectangle, for example, ArUco marker identifiers, neural network labels, information from QR codes.
 - _contour_ - Draws the outline of the object, if any and does not exceed the number of points, defined by _maxContourPoints_ param.

![rviz markers with point cloud](images/MainNode/ExampleRviz1.png)
![rviz markers with point cloud](images/MainNode/ExampleRviz2.png)

Simple Objects are also drawn with green, when the tracker is running, the color changes to yellow and red, respectively. Complex Objects are also drawn with cyan.

![rviz markers with point cloud](images/MainNode/ExampleRviz3.png)

Also for Complex Objects, the general frame is drawn with a thicker line. For Simple Objects that are part of a Complex, all _visualization_types_ settings apply. For the Complex Objects only _main_text_ and _rects_ make sense.
