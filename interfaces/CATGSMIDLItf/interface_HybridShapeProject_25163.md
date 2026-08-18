# HybridShapeProject (Object)

*** Represents the hybrid shape project feature object.***  

 **Role**: To access data of the hybrid shape project feature.
 The data includes:
 
 -  The element to project which is a point or a curve 
 -  The support element which is a curve or a surface 
 -  The projection type ( normal or along a direction) 
 -  The projection direction if needed 
 -  The option to have either the nearest solution or all solutions   
 
 Use the CATIAHybridShapeFactory to create HybridShapeFeatures objects.
 
   **See also:** 

---

 ## Property Index
 
    [**Direction**](#Direction)
  Returns or sets the projection direction.
 
    [**ElemToProject**](#ElemToProject)
  Returns or sets the element to project.
 
    [**ExtrapolationMode**](#ExtrapolationMode)
  Returns or sets the extrapolation mode.
 
    [**MaximumDeviationValue**](#MaximumDeviationValue)
  Sets or Gets the maximum deviation allowed for smoothing operation.
 
    [**Normal**](#Normal)
  Returns or sets the direction option.
 
    [**SmoothingType**](#SmoothingType)
  Sets or Gets Smoothing Type.
 
    [**SolutionType**](#SolutionType)
  Returns or sets the solution type.
 
    [**Support**](#Support)
  Returns or sets the support element.
 
    [**p3DSmoothing**](#p3DSmoothing)
  Returns or sets the '3D Smoothing' option.

 ## Properties   

 **Example**:
 This example retrieves in `Dir` the direction for the
 `Project` hybrid shape feature.


 **Example**:
 This example retrieves in `ExtrapolMode` the solution type for the
 `Project` hybrid shape feature.


 **Example**:
 This example retrieves in `DeviationValue` the maximum deviation value for the
 `Project` hybrid shape feature.


 **Example**:
 This example retrieves in `NormalOption` the support for the
 `Project` hybrid shape feature.


 **Role**:
   Smoothing type   
 
    : 0 -> No Smoothing   
 
    : 2 -> G1 Smoothing : Enhance current continuity to tangent continuity   
 
	  : 3 -> G2 Smoothing : Enhance current continuity to curvature continuity   

 **Example**:
 This example retrieves in `SType` the smoothing type for the
 `Project` hybrid shape feature.


 **Example**:
 This example retrieves in `SolType` the solution type for the
 `Project` hybrid shape feature.


 **Example**:
 This example retrieves in `3DSmoothingOption` the support for the
 `Project` hybrid shape feature.


---
