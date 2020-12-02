# OpenCV installation
## Why update
- If you use ROS below Noetic, it is highly recommended to update OpenCV to 4th version, because earlier versions may not support such modules as DNN or tracking. 
- If you want use feature detectors which are outside of basic OpenCV.

## Check version
Check preinstalled with ROS OpenCV version possibly with command:
```bash
pkg-config --modversion opencv
```
Note, that command shows only one installed version. If you have more than one, it is unable to check them with this command.

## Download sources
```bash
cd ~
git clone https://github.com/opencv/opencv.git
cd opencv && git checkout 4.2.0
cd ~
git clone https://github.com/opencv/opencv_contrib.git
cd opencv_contrib && git checkout 4.2.0
```
## Configure
```bash
cd ~/opencv && mkdir build && cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D WITH_TBB=ON -D WITH_V4L=ON -D OPENCV_EXTRA_MODULES_PATH=/home/opencv_contrib/modules -D OPENCV_ENABLE_NONFREE=ON -D WITH_CUDA=OFF -D BUILD_EXAMPLES=ON ..
```
`Note:` path in `OPENCV_EXTRA_MODULES_PATH` better be absolute.

During configuration, some errors can occur. 
- _linux/videodev.h: No such file or directory compilation terminated._
First check if OPENCV_EXTRA_MODULES_PATH in command afore contains correct path to opencv_contrib.
If same, try
```bash
sudo apt-get install libv4l-dev
cd /usr/include/linux
sudo ln -s ../libv4l1-videodev.h videodev.h
```
- _No such file or directory #include <sys/videoio.h>_
First check if OPENCV_EXTRA_MODULES_PATH in command afore contains correct path to opencv_contrib.
If same try to add to cmake command `-D WITH_LIBV4L=OFF`.

- _No file stdlib.h_
Try to add cmake command `-D ENABLE_PRECOMPILED_HEADERS=OFF`

## Make
Find how many process are available 
```bash
nproc
```
Make with that number of processes
```bash
make -j<NUM PROC> 
```
It is takes some time
```bash
sudo make install
sudo sh -c 'echo "/usr/local/lib" >> /etc/ld.so.conf.d/opencv.conf'
sudo ldconfig
```

## ROS compability
TODO

## Uninstall
If you want uninstall THAT opencv
```bash
cd ~/opencv/build
sudo make uninstall
```