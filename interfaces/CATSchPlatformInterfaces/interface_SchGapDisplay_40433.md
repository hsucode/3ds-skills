# SchGapDisplay (Object)

***  Manage the graphical representation of a schematic route.***  

---

 ## Method Index
 
    [**IsGapShown**](#IsGapShown)
  Query whether gaps are shown (gap attributes exist).
 
    [**SetGap**](#SetGap)
  Add gap display attributes on the route.
 
    [**UnsetGap**](#UnsetGap)
  Remove gap display attributes on the route.

 ## Methods   

   **Parameters:**

     oBYes
      If TRUE,  then gaps are shown     (gap attributes exist).
   If FALSE, then gaps are not shown (gap attributes do not exist).

   Example:  


   **Parameters:**

     iLUKRoutes
      A list of routes to be processed, default is NULL
   (if NULL, then all routes in model are processed). 
   Members are CATISchRoute interface pointers. 

   Example:  
