Utility to retrieve [Histogram Color](HistColor) parameters by point color setting.

To launch using a webcam, use the attached launch file. [Usb_cam](http://wiki.ros.org/usb_cam) package required.
```bash
roslaunch extended_object_detection hist_color_params_collector_contour.launch
```
 - __hist_name__ (string, default: MyHist) The name of the output histogram with no extension. If the next parameter is not specified, then the generated histogram will be saved in the extended_object_detection/config/object_base_example/histograms folder with the parameter name and .yaml extension.
 - __hist_path__ (string, default: extended_object_detection/config/object_base_example/histograms) The path and name of the histogram, if specified, ignores the previous parameter.
When you press ESC, the utility will write an XML description of the configured object to the console and close, including the node usb-cam.

## 1. Subscribed topics
*  __image_raw__ ([sensor_msgs/Image](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Image.html)) image topic

## 2. Interface
The interface provides a slider for the size of the object ([size attribute on the image](SizeAttribute) is used), as well as the image with the recognition result with the current parameters.

![utility interface](images/Utilities/hist_contour_util_interface.png "utility interace")

## 3. Guides
### 3.1. Quick guide
1. Place the object of interest in the field of view of the camera.
2. Click the left mouse button to indicate a point of the contour. Pick at least three points. Please note that the histogram will be built over the area of ​​the image on which the first point was specified. When finished with the contour, click in the image window with the right mouse button, then a histogram will be built on the selected area, which will be used for recognition. If you are not satisfied with the recognition result, then define a new contour as described above.
3. Move the size slider to filter out fractal objects.
4. Press ESC and copy the object parameters from the console.
### 3.2. Video guide
 - __Language:__ russian
 - __Subtitles:__ no

[![hsv utility tutorial](images/Utilities/hist_contour_video_preview.png)](https://youtu.be/zFlWisN7gGs)