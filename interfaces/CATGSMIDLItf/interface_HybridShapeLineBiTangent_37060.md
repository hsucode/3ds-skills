# HybridShapeLineBiTangent (Object)

*** Line tangent to a curve.***  

 **Role**: To access data of the line feature created to
  be tangent to two entities---

 ## Property Index
 
    [**Curve1**](#Curve1)
  Returns or Sets the first tangency curve lying on the support surface.
 
    [**Element2**](#Element2)
  Returns or Sets the second tangency element (point, curve) lying on the support surface.
 
    [**Support**](#Support)
  Returns or Sets the supporting surface.

 ## Method Index
 
    [**GetChoiceNo**](#GetChoiceNo)
  Returns  a sequence which identifies a solution among all possibilities.
 
    [**GetLengthType**](#GetLengthType)
  Gets the length type
 Default is 0.
 
    [**SetChoiceNo**](#SetChoiceNo)
   Sets a sequence which identifies a solution among all possibilities.
 
    [**SetLengthType**](#SetLengthType)
  Sets the length type
 Default is 0.

 ## Properties   

 ## Methods   

 **Example**:
 
 This example retrieves in `vakl1,val2,val3,val4,val5` parameters for solutions  
 for the `LineBiTangent` hybrid shape feature.


   **Parameters:**

     oType
      The length type = 0 : length               - the line is limited by its extremities
                   = 1 : infinite             - the line is infinite
                   = 2 : infinite start point - the line is infinite on the side of the start point
                   = 3 : infinite end point   - the line is infinite on the side of the end point

 **Example**:
 
 This example retrieves in `vakl1,val2,val3,val4,val5` parameters for solutions  
 for the `LineBiTangent` hybrid shape feature.


   **Parameters:**

     iType
      The length type = 0 : length               - the line is limited by its extremities
                   = 1 : infinite             - the line is infinite
                   = 2 : infinite start point - the line is infinite on the side of the start point
                   = 3 : infinite end point   - the line is infinite on the side of the end point

---
