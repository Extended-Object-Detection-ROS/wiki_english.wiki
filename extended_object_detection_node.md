# extended_object_detection_node
Package main node provides ROS-interface. Node allows to subscribe on multiple cameras (but if [tracking](tracking) is used, provide only one source).


## 1. ROS-interface
### 1.1. Parameters
 - _~object_base_ (string, default: none) **Must be provided**. Path to XML-file of object base (also know as config file).
 - _~rgb_image_topics_ (list of strings, default: []) **Must be provided**. Names of input topics with RGB-images. Must contain at least one topic.
 - _~rgb_info_topics_ (list of strings, default: []) **Must be provided**. Names of input topics with camera information to _rgb_image_topics_ (must be same size). 
 - _~depth_image_topics_ (list of strings, default: []) Names of input topics with depth-map images (if used). If provided must be same size as _rgb_image_topics_.
 - _~depth_info_topics_ (list of string, default: []) Names of input topics with camera information of depth-map images. Must be same size as _depth_image_topics_. 
 - _~publish_image_output_ (bool, default: false) If true, then the image with the recognition results will be published in the _~detected_image_ topic.
 - _~rate_limit_sec_ (double, default: 0.1) Limits of detecting rate. Frame will be skipped if time between previous detection and current time is less
 - _~allowed_lag_sec_ (double, default: 0.0) If time stamp between new frame and current time is less, this frame will be rejected. If ==0 no frames will be rejected.
 - _~subs_queue_size_ (int, default: 10) Queue size for camera topic synchronization. 
 - _~stats_window_ (int, default: 10) Window size for detection rate calculation.
 - _~use_actual_time_ (bool, default: false) If true, that all time stamps of detection result will be current time, if false stamp of source frame
 - _~publish_markers_ (bool, default: false) If true, then the node will publish MarkerArray for rviz.
 - _~selected_on_start_simple_objects_ (list of ints, default: empty) If empty, then all Simple Objects specified in the database will be recognized. If the first element is -1, then none will be recognized, otherwise only Simple Objects with the specified identifiers will be recognized.
 - _~selected_on_start_complex_objects_ (list of ints, default: empty) If empty, then all Complex Objects specified in the database will be recognized. If the first element is -1, then none will be recognized, otherwise only Complex Objects with the specified identifiers will be recognized. 
 - _~print_info_ (bool, default: true) Prints rate and proceed frame number on output image.
### 1.2. Subscribed topics
As specified in _rgb_image_topics_, _rgb_info_topics_, _depth_image_topics_ and _depth_info_topics_.
### 1.3. Published topics
 - _~simple_objects_ ([extended_object_detection/SimpleObjectArray](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_msg#7-simpleobjectarray)) detected Simple Objects info.
 - _~complex_objects_ ([extended_object_detection/ComplexObjectArray](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_msg#8-complexobjectarray)) detected Complex Objects info.
 - _~detected_image_#_ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) One topic for each input RGB-image with detection result, publishes only if _publishImage_ param is true.
 - _~simple_objects_markers_ ([visualization_msgs/MarkerArray](http://docs.ros.org/melodic/api/visualization_msgs/html/msg/MarkerArray.html)) Markers of detected Simple Objects for rviz. Publishes only if _publishMarkers_ parameter is true.
 - _~complex_objects_markers_ ([visualization_msgs/MarkerArray](http://docs.ros.org/melodic/api/visualization_msgs/html/msg/MarkerArray.html)) Markers of detected Complex Objects for rviz. Publishes only if _publishMarkers_ parameter is true.
 - _~stats_ ([extended_object_detection/StatsArray](ros_msg#11-statsarray)) Stats information of number of proceeded, skipped and dropped frames and detection rate.
### 1.4. Services
 - _~set_simple_objects_ ([extended_object_detection/SetObjects](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_srv#1-setsimpleobjects)) Allows to remove/add Simple Objects from the list of recognized objects during the node running.
 - _~set_complex_objects_ ([extended_object_detection/SetObjects](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki/ros_srv#1-setsimpleobjects)) Allows to remove/add Complex Objects from the list of recognized objects during the node running.

 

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


![rviz markers with point cloud](images/MainNode/ExampleRviz1.png)
![rviz markers with point cloud](images/MainNode/ExampleRviz2.png)


Simple Objects are also drawn with green, when the tracker is running, the color changes to yellow and red, respectively. Complex Objects are also drawn with cyan.

![rviz markers with point cloud](images/MainNode/ExampleRviz3.png)

Also for Complex Objects, the general frame is drawn with a thicker line. For Simple Objects that are part of a Complex, all _visualization_types_ settings apply. For the Complex Objects only _main_text_ and _rects_ make sense.

