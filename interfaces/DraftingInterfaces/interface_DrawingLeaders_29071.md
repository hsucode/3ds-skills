# DrawingLeaders (Object)

 A collection of all the drawing leaders currently managed by a
 drawing view of drawing sheet in a drawing document.  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a drawing leader and adds it to the DrawingLeaders collection.
 
    [**Item**](#Item)
  Returns a drawing leader using its index from the DrawingLeaders collection.
 
    [**Remove**](#Remove)
  Removes a drawing leader from the DrawingLeaders collection.

 ## Methods   

   **Parameters:**

     iHeadPointX,iHeadPointY
      The x and y coordinates of head side of drawing leader

   **Returns:** 
    The created drawing leader 
 
 **Example:**
 
 The following example creates a drawing leader
 and retrieved in MyLeader in the drawing text collection
 of the MyText drawing text.
 This text belongs to the drawing text collection of the drawing view


   **Parameters:**

     iIndex
      The index of the drawing leader to retrieve from the collection of drawing arows.
   As a numerics, this index is the rank of the drawing leader in the collection.
   The index of the first drawing leader in the collection is 1, and
   the index of the last drawing leader is Count.

   **Returns:** 
    The retrieved drawing view 
 **Example:**
 
 This example retrieves in ThisDrawingLeader the second drawing leader,
 in the drawing view collection of the active view
 in the active sheet, in the active document supposed to be a drawing document.


   **Parameters:**

     iIndex
      The index of the drawing leader to remove from
   the collection of drawing leaders.
   As a numerics, this index is the rank of the drawing leader
   in the collection.
   The index of the first drawing leader in the collection is 1, and
   the index of the last drawing leader is Count.

 **Example:**
 
 The following example removes the third drawing leader 
 in the drawing leader collection of the active view
 of the active document, supposed to be a drawing document.


---
