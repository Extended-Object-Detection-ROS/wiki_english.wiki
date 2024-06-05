# Extended Object Detection

[>>> Russian Version (outdated)](https://github.com/Extended-Object-Detection-ROS/extended_object_detection/wiki)

![cv_to_ros](images/Cv_to_ROS.png)
This package is a solution in the field of computer vision, which contains a set of various methods for detecting objects, united by one interface. To use the package, you do not need to dive into the API, all detection settings are available through a single configuration file.
The package is developed within the "recognition by parts" paradigm, which allows you to specify various attributes of an object, such as image, color, shape, size, etc. These attributes are recognized separately and then aggregated into integral objects.
In addition to recognizing simple objects, the package allows you to specify their combinations, detecting a complex object, which is a set of simple objects and relationships between them.
The package provides a full-fledged ROS interface that allows you to use it in robotics tasks.

Some demos and intros to package, but unfortunatly exclusively on russian.  
[![demo video of package features (on russian)](images/MVP_video_prewiev.png "demo video of package features")](https://youtu.be/zAerSnBkyfY)
[![demo video of package features (on russian)](images/MEETUP_video_prewiev.png "demo video of package features ")](https://youtu.be/2qwgAfdnEt0)

# Content

### 1. ROS-interface
1.1. [Nodes](ros_nodes)

1.2. [Messages](ros_msg)

1.3. [Services](ros_srv)

### 2. Interacting with a package through a configuration file
2.1. [Common structure of the configuration file](common_objectbase)

2.2. [Simple objects](simpleobject_detection)

2.3. [Complex objects](complexobject_detection) 

### 3. Install Guides

3.1. [Package install](eod_install)

3.2. [Zbar](zbar_install) (optional)

3.3. [OpenCV contrib for ROS Noetic](opencv_contrib_noetic_install) (optional)

3.4. [OpenCV 4.2.0 for ROS Melodic and below](opencv4_lower_noetic_install) (optional)(wip)

3.5. [Libtorch](Libtorch_install) (optional)(wip)

3.6. [Dlib](dlib_install) (optional)

3.7. [igraph](igraph_install) (optional)

3.8. [Install on Jetson](jetson_install)

### 4. Usage Guides

4.1. [Test launch (camera and kinect)](test_launch)

4.2. [Test launch on bags](test_bag_launch)

4.3. [Supported videos](videos)

### 5. Troubleshooting

5.1. [Error description](error_list)

5.2. [Feedback](feedback_error)


### 6. Developing

6.1. [TO DO list](to_do_list)

6.2. Adding own attributes guide (wip)

6.3. Adding own relationships guide (wip)

