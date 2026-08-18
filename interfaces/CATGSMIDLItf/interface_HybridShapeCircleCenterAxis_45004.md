# HybridShapeCircleCenterAxis (Object)

***   Represents the hybrid shape circle object defined using a point and axis/line.***  

 **Role**: To access the data of the hybrid shape circle center axis object.
 This data includes:
 
 - Point
 - Axis/Line 
 - Value of radius/diameter 
 - Diameter Mode 
 - Projection Mode 
 
 Use the CATIAHybridShapeFactory to create a HybridShapeCircleCenterAxis object.
 
   **See also:** 

---

 ## Property Index
 
    [**Axis**](#Axis)
  Returns or sets the Axis of the circle.
 
    [**Diameter**](#Diameter)
  Returns the circle diameter.
 
    [**DiameterMode**](#DiameterMode)
   Returns or sets the DiameterMode.
 
    [**Point**](#Point)
  Returns or sets the Point of the circle.
 
    [**ProjectionMode**](#ProjectionMode)
   Returns or sets the ProjectionMode.
 
    [**Radius**](#Radius)
  Returns the circle radius.

 ## Properties   

 **Example**:
 
 This example retrieves in `CircleAxis` the Axis of plane in which circle is lying
 from `HybShpCircle` hybrid shape circle center axis feature


 **Example**:
 
 This example retrieves in `CirclePoint` the point used for
 center computation from `HybShpCircle` hybrid shape circle center axis feature
