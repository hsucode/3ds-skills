# HybridShapeReflectLine (Object)

*** Represents the hybrid shape reflect line feature object.***  

 **Role**: To access the data of the hybrid shape reflect line feature object.
 This data includes:
 
 -  The surface used to create the reflect line 
 -  The direction (cylindrical)
 -  The origin (conical)
 -  The angle value
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeReflectLine object.
 
   **See also:** 

---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns or sets the angle used to create the reflectline.
 
    [**Direction**](#Direction)
  Returns or sets the direction used to create the cylindrical reflectline.
 
    [**OrientationDirection**](#OrientationDirection)
  Returns or sets the direction orientation used to compute the reflect line.
 
    [**OrientationSupport**](#OrientationSupport)
  Returns or sets the support orientation used to compute the reflect line.
 
    [**Origin**](#Origin)
  Returns or sets the origin point used to create the conical reflectline.
 
    [**SourceType**](#SourceType)
  Returns or sets whether the reflectline curve is or should be created  
 with infinite light source (cylindrical) or with finite point light source (conical).
 
    [**Support**](#Support)
  Returns or sets the support surface used to create the reflectline.
 
    [**TypeSolution**](#TypeSolution)
  Returns or sets whether the reflectline curve is or should be created with the normal
 to the support or the tangent plane to the support.

 ## Method Index
 
    [**InvertOrientationDirection**](#InvertOrientationDirection)
  Inverts the orientation of direction.
 
    [**InvertOrientationSupport**](#InvertOrientationSupport)
  Inverts the orientation of support.

 ## Properties   

 **Example**:
 
 This example retrieves in `Ang` the angle for the `RelectLine` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Dir` the direction for the cylindrical `RelectLine` hybrid shape feature.


 ## Methods   
