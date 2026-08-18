# HybridShapeCircleTritangent (Object)

*** Represents the hybrid shape circle object tangent to three curves.***  

 **Role**: To access the data of the hybrid shape circle object.
 This data includes:
 
 - The three curves to which the circle is tangent
 - The surface that supports the circle
 - The orientation of each curve
 
 Use the CATIAHybridShapeFactory to create a HybridShapeCircleTritangent object.
 
   **See also:** 

---

 ## Property Index
 
    [**BeginOfCircle**](#BeginOfCircle)
  Return or Set the number of the beginning curve of the circle.
 
    [**Curve1**](#Curve1)
  Returns or sets the first curve to which the circle is or will be tangent.
 
    [**Curve2**](#Curve2)
  Returns or sets the second curve to which the circle is or will be tangent.
 
    [**Curve3**](#Curve3)
  Returns or sets the thirs curve to which the circle is or will be tangent.
 
    [**DiscriminationIndex**](#DiscriminationIndex)
  Return or set the discrimination index of the current circle.
 
    [**Orientation1**](#Orientation1)
  Returns or sets the orientation of the first curve to which the circle is tangent.
 
    [**Orientation2**](#Orientation2)
  Returns or sets the orientation of the second curve to which the circle is tangent.
 
    [**Orientation3**](#Orientation3)
  Returns or sets the orientation of the third curve to which the circle is tangent.
 
    [**Support**](#Support)
  Returns or sets the circle support surface.
 
    [**TangentOrientation1**](#TangentOrientation1)
  Returns or sets the tangent orientation of the circle first reference element.
 
    [**TangentOrientation2**](#TangentOrientation2)
  Returns or sets the tangent orientation of the circle second reference element.
 
    [**TangentOrientation3**](#TangentOrientation3)
  Returns or sets the tangent orientation of the circle third reference element.
 
    [**TrimMode**](#TrimMode)
  Returns or sets whether the circle reference curves are or should be trimmed.

 ## Properties   

 **Example**:
 
 This example sets the orientation of the first curve to which
 the `HybShpCircle` hybrid shape circle is tangent
 to reverse.


 **Example**:
 
 This example retrieves in `HybShpCircleOrientation` the orientation
 of the second curve to which the `HybShpCircle` hybrid shape circle is tangent.


 **Example**:
 
 This example sets the orientation of the third curve to which
 the `HybShpCircle` hybrid shape circle is tangent
 to reverse.
