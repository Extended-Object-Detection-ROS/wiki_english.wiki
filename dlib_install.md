[Dlib](http://dlib.net/) provides impressive functionality for image processing, primarily with trainable approaches. The following functionality is available in this package:
 - Face recognition attribute [FaceDlib](FaceDlibAttribute)


# Install
__1. Choose directory for source__

```bash
cd
mkdir Lib
cd Lib
```
__2. Clone repository from github__

```bash
git clone https://github.com/davisking/dlib
```
__3. Tell the package to use dlib__

In file CMakeLists.txt of extended_object_detection replace line 
```cmake
set(DLib OFF)
```
with
```cmake
set(DLib ON)
```
Also in line
```cmake
add_subdirectory(/home/anton/Lib/dlib dlib_build)
```
Check the path is correct. It must match the path to which was chosen in paragraph 1.

__4. Rebuild project__
```bash
cd catkin_ws
catkin_make
```
or
```bash
cd catkin_ws
catkin build extended_object_detection
```


