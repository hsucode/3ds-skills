# HybridShapeCurvePar (Object)

*** Represents the hybrid shape curve parameter object.***  

 **Role**: To access the data of the hybrid shape curve parameter object.
 This data includes:
 
 - The face to process
 - The offset parameter.
 
 Use the  to create a HybridShapeCurvePar object.
---

 ## Property Index
 
    [**CurveOffseted**](#CurveOffseted)
  Returns or sets the offset curve of the curve parameter object.
 
    [**CurveParLaw**](#CurveParLaw)
  Returns or sets the offset law.
 
    [**CurveParType**](#CurveParType)
  Returns or sets the corner type.
 
    [**Geodesic**](#Geodesic)
   Returns or sets Geodesic mode.
 
    [**InvertDirection**](#InvertDirection)
   Returns or sets the orientation.
 
    [**InvertMappingLaw**](#InvertMappingLaw)
   Returns or sets the mapping orientation of the law (if offset is specified by a law).
 
    [**KeepBothSides**](#KeepBothSides)
  Returns or sets the both sides mode of the curve parameter object.
 
    [**LawType**](#LawType)
  Returns or sets the law type.
 
    [**MaximumDeviationValue**](#MaximumDeviationValue)
  Sets or Gets the maximum deviation allowed for smoothing operation.
 
    [**Offset**](#Offset)
  Returns the offset parameter of the curve parameter object.
 
    [**Offset2**](#Offset2)
  Returns the second offset parameter of the curve parameter object.
 
    [**OtherSide**](#OtherSide)
  Returns the other side of parallel curve if both sides mode is on.
 
    [**PassingPoint**](#PassingPoint)
  Returns or sets the passing point of the curve parameter object.
 
    [**SmoothingType**](#SmoothingType)
  Returns or sets the smoothing Type.
 
    [**Support**](#Support)
  Returns or sets the support of the curve.
 
    [**p3DSmoothing**](#p3DSmoothing)
  Returns or sets the '3D Smoothing' option.

 ## Method Index
 
    [**GetPlaneNormal**](#GetPlaneNormal)
  Returns the Normal of the plane created when the Support of the curve is not specified.
 
    [**PutPlaneNormal**](#PutPlaneNormal)
  Sets the Normal of the plane created when the Support of the curve is not specified.

 ## Properties   

 **Example**:
 
 This example retrieves in `oLaw` the offset law
 for the `hybShpCurvePar` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oCurveParType` the curve par type
 for the `hybShpCurvePar` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oLawType` the law type
 for the `hybShpCurvePar` hybrid shape feature.


 **Example**:
 This example retrieves in `DeviationValue` the maximum deviation value for the
 `CurvePar` hybrid shape feature.


 **Example**:
 This example retrieves in `SType` the smoothing type for the
 `CurvePar` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oElem` the support of the curve
 for the `hybShpCurvePar` hybrid shape feature.


 **Example**:
 This example retrieves in `3DSmoothingOption` the support for the
 `Project` hybrid shape feature.


 ## Methods   

   **Parameters:**

     oNormal
       Plane normal. It is returned as an array of three coordinates in SafeArrayVariant
 
 **Example**:
 
 This example retrieves in `oNormal` the normal
 of the `hybShpCurvePar` plane created.

 You can access each normal coordinate as follows:
  
    `x` is in `oNormal(0)`
    `y` is in `oNormal(1)`
    `z` is in `oNormal(2)`

   **Parameters:**

     iNormal
       
     iNormal[0]
      The X Coordinate of the normal vector 
   
     iNormal[1]
      The Y Coordinate of the normal vector
   
     iNormal[2]
      The Z Coordinate of the normal vector

---
