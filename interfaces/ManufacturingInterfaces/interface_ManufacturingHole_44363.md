# ManufacturingHole (Object)

*** Hole Feature in Machining domain.***  

---

 ## Property Index
 
    [**Depth**](#Depth)
  Returns the hole depth.
 
    [**Diameter**](#Diameter)
  Returns the hole diameter.

 ## Method Index
 
    [**GetDirection**](#GetDirection)
  Returns the hole direction with absolute coordinates.
 
    [**GetOrigin**](#GetOrigin)
  Returns the origin point which the hole is anchored to.

 ## Properties   

   **Returns:** 
    oDepth    A CATIALength object controlling the hole depth
   (@see CATIALength for more information)
 
 **Example:**
 The following example returns in holeDepth the depth of
 hole firstHole:


   **Returns:** 
    oDiameter    A CATIALength object controlling the hole diameter
   (@see CATIALength for more information)
 
 **Example:**
 The following example returns in holeDiam the diameter of
 hole firstHole:


 ## Methods   

   **Returns:** 
    3 doubles: X, Y, Z - direction coordinates 
 **Example:**
 The following example returns in X, Y, Z the direction coordinates
 of hole firstHole:


   **Returns:** 
    3 doubles: X, Y, Z - Hole origin point coordinates 
 **Example:**
 The following example returns in X, Y, Z the origin coordinates of
 hole firstHole:


---
