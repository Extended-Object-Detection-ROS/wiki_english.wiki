# Libtorch
[Libtorch](https://pytorch.org/cppdocs/installing.html) is C++ API of torch machine learning library.

# Install
Download and unzip libtorch.  
In CMakeLists.txt file of ExtendedObjectDetection project change line __12__:
```cmake
set(torch OFF)
```
to
```cmake
set(torch ON)
```
And specify path to unzipped libtorch in line __43__:
```torch
list(APPEND CMAKE_PREFIX_PATH "/home/anton/Lib/libtorch")
```
Then rebuild project.