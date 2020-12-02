# Rough Distance Solver
## 1. Overview
This add-on for SimpleObject is calculates distance to object if its real sizes is known. This only works if detected object has no strong prespectictive, like spheres, cubes and cylinders. Distance is calculated used [PnP](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#solvepnp) transform.

## 2. XML Description
### 2.1. Parameters
Tag _Addon_ with parameters:
* __Type__ (string, must be RoughDist) Type of add-on.
* __realHeight__ (double, default: 0) Real height of object in meters.
* __realWidth__ (double, default: 0) Real height of object in meters.
Only one of real size param is used for calculation. Those which has not zero value. If both not zero, height is used.
### 2.2. Example
```xml
<Addon Type="RoughDist" realHeight="0.22"/>
```

## 3. Example
TODO Film an video with yarp5 robot
