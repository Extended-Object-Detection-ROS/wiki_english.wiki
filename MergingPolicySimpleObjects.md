# Simple Object attribute merge policy
Let's remind that a Simple Object is a set of attributes, and software detectors correspond to attributes. These detectors work independently and return a different output, which, however, must be uniform within a single object. This applies to bounding rectangles, contours and positions in three-dimensional space. Bounding rectangles and contours can be merged in different ways. The most common options are intersection and union, so the corresponding policies have been added in the Simple Object description (the MergingPolicy parameter in the SimpleObject tag):
 - __Intersection__ Basic merge policy, used by default.
 - __Union__ 
```xml
 <SimpleObject Name="Aruco6Black" ID="42" MergingPolicy="Union">              
        <Attribute Type="Detect">Aruco6</Attribute>
        <Attribute Type="Detect">HSVColorBlack</Attribute>            
 </SimpleObject>

```

## 1. Bounding rectangles
The merge policy for rectangles is used in the IOU Matcher (see [section 2](simpleobject_detection#2)).
  - When two rectangles _intersect_, the third one is matched according to the standard scheme.
  - When _uniting_ two rectangles are matched the third, which is the minimum rectangle containing the original ones.

![merging policy rect example](images/Detection/MergingPolicyRects.png)
## 2. Contours
For contours, _intersection_ and _union_ in the classical sense are used. The current implementation uses the OpenCV functionality, which cannot be called fast. If you do not want to waste processor time on this, then disable the export of the contour for the attributes with the Contour = "false" parameter.

![merging policy rect example](images/Detection/MergingPolicyContours.png)
## 3. Positions in space
Also, some signs can give out the position of an object in space. In this implementation, the position is the average point of all available non-single positions. This is independent of the selected merge policy.