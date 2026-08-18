# SchRouteAlternateGraphic (Object)

***  Manage alternative graphical primitives of a schematic route.***  

---

 ## Method Index
 
    [**AddAlternateGraphic**](#AddAlternateGraphic)
  Add an alternate graphical primitive to a route.
 
    [**ListAlternateGraphics**](#ListAlternateGraphics)
  Lists the alternate graphics of a route.
 
    [**RemoveAllAlternateGraphics**](#RemoveAllAlternateGraphics)
  Removes all alternate graphical primitives.
 
    [**RemoveAllAlternateGraphicsOfStyle**](#RemoveAllAlternateGraphicsOfStyle)
  Removes all alternate graphical primitives of the given style.
 
    [**RemoveAlternateGraphic**](#RemoveAlternateGraphic)
  Remove an alternate graphical primitive from a route.

 ## Methods   

   **Parameters:**

     iInitialXYPosition
      The initial position for calculating the display of the graphic.
   If NULL, the start point will be calculated based on the route
   graphic path of the first assembly member to this Schematic component.
 
     oAddedGRR
      The route alternate graphical primitive that is added to the route.

   Example:  


   **Parameters:**

     oLGRR
      A list of the alternate graphic objects.

   Example:  


   **Parameters:**

     iStyle
      An enum of the style of alternate graphic to remove.

   Example:  


   **Parameters:**

     iGRRToBeRemoved
      The route alternate graphic to be removed from the route.  The input
   graphic will be removed as long as there are at least two alternate
   graphics of that style on the route.

   Example:  


---
