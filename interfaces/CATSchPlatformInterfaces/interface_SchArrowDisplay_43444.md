# SchArrowDisplay (Object)

***  Manage the graphical representation of a schematic route.***  

---

 ## Method Index
 
    [**IsArrowShown**](#IsArrowShown)
  Query whether flow arrows are shown (arrow attributes exist).
 
    [**SetArrow**](#SetArrow)
  Add arrow display attributes on the route.
 
    [**UnsetArrow**](#UnsetArrow)
  Remove arrow display attributes on the route.

 ## Methods   

   **Parameters:**

     oBYes
      If TRUE,  then Flow arrows are shown     (arrow attributes exist).
   If FALSE, then Flow arrows are not shown (arrow attributes do not exist).

   Example:  


   **Parameters:**

     iGRR
      iGRR means apply only to segments of iGRR.
   (if iGRR = NULL, apply to segments of all GRR's of the route,
    and ignore iSegNum)
 
     iSegNum
      iSegNum = 0 means apply to all segments of iGRR.
   iSegnum > 0 means apply to only to segment number iSegNum iGRR.

   Example:  


   **Parameters:**

     iGRR
      iGRR means apply only to segments of iGRR.
   (if iGRR = NULL, apply to segments of all GRR's of the route,
    and ignore iSegNum)
 
     iSegNum
      iSegNum = 0 means apply to all segments of iGRR.
   iSegnum > 0 means apply to only to segment number iSegNum iGRR.

   Example:  


---
