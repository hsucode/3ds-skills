# HybridShapeLinePtPt (Object)

*** Represents the hybrid shape line between two points feature object.***  

 **Role**: To access the data of the line feature created between two points.
 Use the  CATIAHybridShapeFactory to create a HybridShapeLinePtPt object.
 
   **See also:** 
   
   **See also:** 
   
   **See also:** 

---

 ## Property Index
 
    [**BeginOffset**](#BeginOffset)
  Returns the start length of the line.
 
    [**EndOffset**](#EndOffset)
  Returns the end length of the line.
 
    [**PtExtremity**](#PtExtremity)
  Returns or Sets the extremity point of the LinePtPt(Second Point).
 
    [**PtOrigine**](#PtOrigine)
  Returns or Sets the origin point of the LinePtPt(First point).
 
    [**Support**](#Support)
  Returns or Sets the supporting  surface.

 ## Method Index
 
    [**GetLengthType**](#GetLengthType)
  Gets the length type
 Default is 0.
 
    [**GetSymmetricalExtension**](#GetSymmetricalExtension)
  Gets whether the symmetrical extension of the line is active.
 
    [**RemoveSupport**](#RemoveSupport)
  Removes the support surface.
 
    [**SetLengthType**](#SetLengthType)
  Sets the length type
 Default is 0.
 
    [**SetSymmetricalExtension**](#SetSymmetricalExtension)
  Sets the symmetrical extension of the line (start = -end).

 ## Properties   

 **Example**:
 
 This example retrieves in `oStart` the beginning offset length   
 for the `LinePtPt` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oEnd` the starting length   
 for the `LinePtPt` hybrid shape feature.


 ## Methods   

   **Parameters:**

     oType
      The length type = 0 : length               - the line is limited by its extremities
                   = 1 : infinite             - the line is infinite
                   = 2 : infinite start point - the line is infinite on the side of the start point
                   = 3 : infinite end point   - the line is infinite on the side of the end point

   **Parameters:**

     oSym
          Symetry flag

   **Parameters:**

     iType
      The length type = 0 : length               - the line is limited by its extremities
                   = 1 : infinite             - the line is infinite
                   = 2 : infinite start point - the line is infinite on the side of the start point
                   = 3 : infinite end point   - the line is infinite on the side of the end point

   **Parameters:**

     iSym
          Symetry flag

---
