# HybridShapePlaneMean (Object)

*** Represents the hybrid shape mean plane feature object.***  

 **Role**: To access the data of the hybrid shape mean plane feature object.
 This data includes:
 
 - The list of points
 
 Use the  CATIAHybridShapeFactory to create a HybridShapePlaneMean object.
 
   **See also:** 

---

 ## Method Index
 
    [**AddPoint**](#AddPoint)
  Adds a point to the mean plane.
 
    [**GetPoint**](#GetPoint)
  Retrieves the point at a given position.
 
    [**GetPos**](#GetPos)
  Gets the position of an element in the list.
 
    [**GetSize**](#GetSize)
  Gets the size of the list (number of points).
 
    [**RemoveAll**](#RemoveAll)
  Removes all elements in the list of points.
 
    [**RemoveElement**](#RemoveElement)
  Removes a point in the list.
 
    [**ReplacePointAtPosition**](#ReplacePointAtPosition)
  Replaces a point in the list at the given position.

 ## Methods   

   **Parameters:**

     iPassingPoint
       The point to add  

Sub-element(s) supported (see 

 object):  
.

   **Parameters:**

     iRank
       The rank of the point to retrieve
 
     oPassingPoint
       The point retrieved at this rank

   **Parameters:**

     iPoint
         point 
   
     oPos
         position of point

   **Parameters:**

     oSize
          position of point

   **Parameters:**

     iRank
       The rank of the point to remove

   **Parameters:**

     oPoint
         point 
   
     iPos
         position of point

---
