# Nodes of Extended Object Detection
## 1. Main nodes
__1.1. [extended_object_detection_node](extended_object_detection_node)__

The main node for this package. Performs object recognition.

## 2. Parameter extraction utilities
__2.1. [hsv_color_params_collector](hsv_color_params_collector)__

Allows you to define the parameters of the [threshold color filtering](HsvColor) attribute.

__2.2. [hist_color_params_collector_point](hist_color_params_collector_point)__

Allows to define the parameters of the [histogram color filtering](HistColor) attribute by specifying the area with dot.

__2.3. [hist_color_params_collector_contour](hist_color_params_collector_contour)__

Allows to define the parameters of the [histogram color filtering](HistColor) attribute by specifying an area with contour.

__2.4. [hough_circle_params_collector](hough_circle_params_collector)__

Allows to define the parameters of the [circle detector by Hough transform](HoughAttribue) attribute .

__2.5. [blob_params_collector](blob_params_collector)__

Allows to define the parameters of the [blob detector](BlobAttribute) attribute .

__2.6. [face_dlib_descriptors_extractor](face_dlib_descriptors_extractor)__

Allows to save parameters of faces to a file for use by [FaceDlib](FaceDLibAttribute) attribute.

## 3. Auxiliary nodesr

__3.1. offline_video__

Recognizes objects in uploaded video and saves video with recognition results.
