# Install Extended Object Detection package

0. This guide assumes that you already have ROS installed and a workspace created for it, if not, then use [this](http://wiki.ros.org/noetic/Installation) and [this](http:// wiki.ros.org/catkin/Tutorials/create_a_workspace) guides.

1. Clone main repository in your workspace src folder
```bash
cd ~/catkin_ws/src # path to your workspace src folder
git clone https://github.com/Extended-Object-Detection-ROS/extended_object_detection.git
```

2. Make your workspace
2.a. If you use catkin_make, then go to the root folder of the workspace and run the make command
```bash
cd ~/catkin_ws # path to your workspace
catkin_make
```
2.b If you use catkin tools, then from any subdirectory of your working environment run the command
```bash
catkin build extended_object_detection
```

3. Then source your workspae
```bash
source ~/catkin_ws/devel/setup.bash # again, make sure that the path to your workspace is correctly specified
```
