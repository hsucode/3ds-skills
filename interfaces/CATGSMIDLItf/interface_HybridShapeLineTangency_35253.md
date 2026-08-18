# HybridShapeLineTangency (Object)

*** Line tangent to a curve.***  

 **Role**: To access data of the line feature created to
  be tangent to a curve at a given point.
 Use the  CATIAHybridShapeFactory to create a HybridShapeLineTangency object.
 
   **See also:** 
   
   **See also:** 
   
   **See also:** 

---

 ## Property Index
 
    [**BeginOffset**](#BeginOffset)
  Returns the start length of the line.
 
    [**Curve**](#Curve)
  Returns or Sets the curve to which the line will be tangent.
 
    [**EndOffset**](#EndOffset)
  Returns the end length of the line.
 
    [**Orientation**](#Orientation)
  Returns or Sets the line orientation.
 
    [**Point**](#Point)
  Returns or Sets the starting point of the line.
 
    [**Support**](#Support)
  Returns or Sets the support surface.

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
 for the `LineTangency` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oEnd` the starting length   
 for the `LineTangency` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oOrientation` the starting length   
 for the `LineTangency` hybrid shape feature.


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
