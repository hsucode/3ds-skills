# Marker2Ds (Object)

***   A collection of Marker2Ds objects.***  

---

 ## Method Index
 
    [**Add2DArrow**](#Add2DArrow)
  Creates an arrow marker 2D and adds it to the marker 2D collection.
 
    [**Add2DCircle**](#Add2DCircle)
  Creates a circle marker 2D and adds it to the marker 2D collection.
 
    [**Add2DFreeHand**](#Add2DFreeHand)
  Creates a free hand drawing marker 2D and adds it to the marker 2D collection.
 
    [**Add2DLine**](#Add2DLine)
  Creates  a line marker 2D and adds it to the marker 2D collection.
 
    [**Add2DPicture**](#Add2DPicture)
  Creates a picture marker 2D and adds it to the marker 2D collection.
 
    [**Add2DRectangle**](#Add2DRectangle)
  Creates a rectangle marker 2D and adds it to the marker 2D collection.
 
    [**Add2DText**](#Add2DText)
  Creates a text marker 2D and adds it to the marker 2D collection.
 
    [**Item**](#Item)
  Returns a marker 2D using its index from the Marker2Ds collection.
 
    [**Remove**](#Remove)
  Removes a marker 2D from the Marker2Ds collection.

 ## Methods   

   **Parameters:**

     iCoordinates
       The coordinates
    
    iCoordinates(0) is the X coordinate of the head point
    iCoordinates(1) is the Y coordinate of the head point
    iCoordinates(2) is the X coordinate of the tail point
    iCoordinates(3) is the Y coordinate of the tail point

   **Returns:** 
       The created marker 2D
 
   Example:  


   **Parameters:**

     iCoordinates
       The coordinates
    
    iCoordinates(0) is the X coordinate of the center
    iCoordinates(1) is the Y coordinate of the center
    iCoordinates(2) is the X coordinate of the a point on the circle
    iCoordinates(3) is the Y coordinate of the a point on the circle

     iFillStatus
       The filling status (1 the figure is filled, 0 the figure is not filled).

   **Returns:** 
       The created marker 2D
 
   Example:  


   **Parameters:**

     iCoordinates
       The coordinates
    
    iCoordinates(0) is the X coordinate of the first point
    iCoordinates(1) is the Y coordinate of the first point
    iCoordinates(2) is the X coordinate of the second point
    iCoordinates(3) is the Y coordinate of the second point
    iCoordinates(n*2-2) is the X coordinate of the n-th point
    iCoordinates(n*2-1) is the Y coordinate of the n-th point

   **Returns:** 
       The created marker 2D
 
   Example:  


   **Parameters:**

     iCoordinates
       The coordinates of the endpoints
    
    iCoordinates(0) is the X coordinate of the first endpoint
    iCoordinates(1) is the Y coordinate of the first endpoint
    iCoordinates(2) is the X coordinate of the second endpoint
    iCoordinates(3) is the Y coordinate of the second endpoint

   **Returns:** 
       The created marker 2D
 
   Example:  


   **Parameters:**

     iCoordinates
       The coordinates of the corners
    
    iCoordinates(0) is the X coordinate of the bottom-left point
    iCoordinates(1) is the Y coordinate of the bottom-left point
    iCoordinates(2) is the X coordinate of the top-right point
    iCoordinates(3) is the Y coordinate of the top-right point

     iPath
       The path to the picture file

   **Returns:** 
       The created marker 2D
 
   Example:  


   **Parameters:**

     iCoordinates
       The coordinates
    
    iCoordinates(0) is the X coordinate of the bottom-left point
    iCoordinates(1) is the Y coordinate of the bottom-left point
    iCoordinates(2) is the X coordinate of the top-right point
    iCoordinates(3) is the Y coordinate of the top-right point

     iFillStatus
       The filling status (1 the figure is filled, 0 the figure is not filled).

   **Returns:** 
       The created marker 2D
 
   Example:  


   **Parameters:**

     iCoordinates
       The coordinates
    
    iCoordinates(0) is the X coordinate of the bottom-left point
    iCoordinates(1) is the Y coordinate of the bottom-left point

     iText
       The text

   **Returns:** 
       The created marker 2D
 
   Example:  


   **Parameters:**

     iIndex
       The index of the marker 2D to retrieve from the collection of Marker2Ds.
    As a numerics, this index is the rank of the marker 2D in the collection.
    The index of the first marker 2D in the collection is 1, and
    the index of the last marker 2D is Count.

   **Returns:** 
       The retrieved marker 2D
 
   Example:  


   **Parameters:**

     iIndex
       The index of the marker 2D to retrieve from he collection of Marker2Ds.
    As a numerics, this index is the rank of the marker 2D in the collection.
    The index of the first marker 2D in the collection is 1, and
    the index of the last marker 2D is Count.

   Example:  


---
