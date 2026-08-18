# SchRouteSymbol (Object)

***  Manage a symbol placed on a route.***  

---

 ## Method Index
 
    [**FlipOverLine**](#FlipOverLine)
  Mirror the symbol over the route segment line on which
 the symbol is positioned.
 
    [**FlipOverOrthogonalLine**](#FlipOverOrthogonalLine)
  Mirror the symbol over the line orthogonal to the route segment
 line on which the symbol is positioned and going through the
 symbol's position point on that segment line.
 
    [**GetGRRRoute**](#GetGRRRoute)
  Get the graphical representation of a schematic route that owns this symbol.
 
    [**GetPosition**](#GetPosition)
  Get the symbol's position on the route that own it.
 
    [**Scale**](#Scale)
  Scale the symbol.
 
    [**SetPosition**](#SetPosition)
  Set the symbol's position on the route that own it.

 ## Methods   

   **Parameters:**

     oGRRRoute
      The graphical representation that owns this symbol.

   Example:  


   **Parameters:**

     oSegNum
      The route segment number.
 
     oSegParm
      The parameter along the segment.

   Example:  


   **Parameters:**

     iDbScaleFactor
      The scale factor to scale the symbol by.

   Example:  


   **Parameters:**

     iSegNum
      The route segment number (<= number of segments in the route).
 
     iSegParm
      The parameter along the segment (0.<=iSegParm<=1.).

   Example:  


---
