# HybridShapeLineNormal (Object)

*** Line defined by a point and a direction normal to a surface.***  

 **Role**: To access data of the line feature created by using 
 the normal direction of a surface
 Use the  CATIAHybridShapeFactory to create a HybridShapeLineNormal object.
 
   **See also:** 
   
   **See also:** 
   
   **See also:** 
   
   **See also:** 

---

 ## Property Index
 
    [**BeginOffset**](#BeginOffset)
  Returns the start length of the line.
 
    [**EndOffset**](#EndOffset)
  Returns the end length of the line.
 
    [**Orientation**](#Orientation)
  Returns or Sets the line orientation.
 
    [**Point**](#Point)
  Returns or Sets the starting point of the line.
 
    [**Surface**](#Surface)
  Returns or Sets the surface to which the line will be normal.

 ## Method Index
 
    [**GetLengthType**](#GetLengthType)
  Gets the length type
 Default is 0.
 
    [**GetSymmetricalExtension**](#GetSymmetricalExtension)
  Gets whether the symmetrical extension of the line is active.
 
    [**SetLengthType**](#SetLengthType)
  Sets the length type
 Default is 0.
 
    [**SetSymmetricalExtension**](#SetSymmetricalExtension)
  Sets the symmetrical extension of the line (start = -end).

 ## Properties   

 **Example**:
 
 This example retrieves in `oStart` the beginning offset length   
 for the `LineNormal` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oEnd` the starting length   
 for the `LineNormal` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oOrientation` the starting length   
 for the `LineNormal` hybrid shape feature.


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
