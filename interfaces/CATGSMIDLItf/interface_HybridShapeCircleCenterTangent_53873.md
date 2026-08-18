# HybridShapeCircleCenterTangent (Object)

***   Represents the hybrid shape circle object defined using a center,  a curve and a support.***  

 **Role**: To access the data of the hybrid shape circle tangent object.
 This data includes:
 
 - The center element
 - The tangent curve 
 - The support 
 - The value of the raduius 
 - and also the type of solution index 
 
 Use the CATIAHybridShapeFactory to create a HybridShapeCircleCenterTangent object.
 
   **See also:** 

---

 ## Property Index
 
    [**BeginOfCircle**](#BeginOfCircle)
  Return or Set the number of the beginning curve of the circle.
 
    [**CenterElem**](#CenterElem)
  Returns or sets the Center Element of the circle.
 
    [**Diameter**](#Diameter)
  Returns the circle diameter.
 
    [**DiameterMode**](#DiameterMode)
   Returns or sets the DiameterMode.
 
    [**DiscriminationIndex**](#DiscriminationIndex)
  Return or set the discrimination index of the current circle.
 
    [**Orientation1**](#Orientation1)
  Returns or sets the orientation of the first curve to which the circle is tangent.
 
    [**Orientation2**](#Orientation2)
  Returns or sets the orientation of the second curve to which the circle is tangent.
 
    [**Radius**](#Radius)
  Returns the circle radius.
 
    [**Support**](#Support)
  Returns or sets the circle support surface.
 
    [**TangentCurve**](#TangentCurve)
  Returns or sets the tangent curve to which the circle will be tangent.
 
    [**TangentOrientation1**](#TangentOrientation1)
  Returns or sets the tangent orientation of the circle first reference element.
 
    [**TangentOrientation2**](#TangentOrientation2)
  Returns or sets the tangent orientation of the circle second reference element.

 ## Properties   

 **Example**:
 
 This example retrieves in `HybShpCircleCenterCurve` the first curve to which
 the `HybShpCircle` hybrid shape circle is Center curve.


 **Example**:
 
 This example sets the orientation of the first curve to which
 the `HybShpCircle` hybrid shape circle is tangent
 to reverse.


 **Example**:
 
 This example retrieves in `HybShpCircleOrientation` the orientation
 of the second curve to which the `HybShpCircle` hybrid shape circle is tangent.


 **Example**:
 
 This example sets the tangent curve to which
 the `HybShpCircle` hybrid shape circle will be tangent to TgtCrv.
