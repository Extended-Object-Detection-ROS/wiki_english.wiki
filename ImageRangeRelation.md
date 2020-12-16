# ImageRange 
The ratio allows you to set the distance in the image between the centers of objects.
The attitude can work in three modes.
- The first mode, when the distance between objects is set directly in pixels. Two objects satisfy the relationship when the distance between them is less than _pxDistHigh_ and greater than _pxDistLow_.
 - The second option, when the distance is set in relation to the diagonal of the image. The relation is fulfilled if the distance between objects is greater than the diagonal of the image multiplied by _distDiagIm_ * (1 - _probDiagIm_) and less than the diagonal of the image multiplied by _distDiagIm_ * (1 + _probDiagIm_).
 - The last option sets the distance relative to the diagonal of the bounding rectangle of the first object. The relationship is satisfied if the distance between objects is greater than the diagonal of the first object multiplied by _distDiagObj_ * (1 - _probDiagObj_) and less than the diagonal of the first object multiplied by _distDiagObj_ * (1 + _probDiagObj_).
To specify a type, you need to specify only those parameters that correspond to this type.

## 1. XML-desciption
### 1.1. Common parameters
 - __Name__ (string, must be set) unique relationship name
 - __Type__ (string, must be ImageRange) relationship type
### 1.2. Special parameters
 - __pxDistHigh__ (int, must be specified for the first mode) Minimum distance threshold in pixels.
 - __pxDistLow__ (int, must be specified for the first mode) Maximum distance threshold in pixels.
 - __distDiagIm__ (double, must be specified for the second mode) Distance in the dimensions of the diagonal of the image. Obviously, only values smaller than 1 make sense for detection.
 - __probDiagIm__ (double, must be specified for the second mode) Tolerance for the second mode, see description above.
 - __distDiagObj__ (double, must be specified for the third mode) The distance in the dimensions of the diagonal of the first object.
 - __probDiagObj__ (double, must be specified for the third mode) Tolerance for the third mode, see description above.

### 1.3. Example
```xml
```
