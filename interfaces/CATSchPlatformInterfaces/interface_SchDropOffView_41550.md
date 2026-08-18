# SchDropOffView (Object)

***  Manage the drop off views in a schematic viewer.***  

---

 ## Method Index
 
    [**AddDropOffView**](#AddDropOffView)
  Adds a drafting view to the schematics diagram.
 
    [**ListDropOffViews**](#ListDropOffViews)
  Lists drafting views in this schematics diagram.
 
    [**RemoveDropOffView**](#RemoveDropOffView)
  Removes a drafting view from the schematics diagram.

 ## Methods   

   **Parameters:**

     iView
      pointer to drafting view to add
 
     oView
      pointer to newly added drafting in this document
 
     iDb2PosXY
      pointer to XY coordinate for placement, if NULL, the position is the same 
   as that of the input view.
 
     iDb1Scale
      scale of view added, if NULL, scale is assumed to be that of the input view.
 
     iDb1Angle
      The view orientation, if NULL, orientation is assumed to be that of the input view.

   Example:  


   **Parameters:**

     oLDropOffViews
      A list of drafting views

   Example:  


   **Parameters:**

     iViewToRemove
      pointer to drafting view to remove

   Example:  


---
