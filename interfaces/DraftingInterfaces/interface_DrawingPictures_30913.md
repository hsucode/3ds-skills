# DrawingPictures (Object)

   A collection of all the drawing pictures currently managed by a
 drawing view of drawing sheet in a drawing document.  

---

 ## Method Index
 
    [**Add**](#Add)
  Inserts a drawing picture in the drawing view and adds it to the DrawingPictures collection.
 
    [**Item**](#Item)
  Returns a drawing picture using its index or its name from the DrawingPictures collection.
 
    [**Remove**](#Remove)
  Removes a drawing picture from the DrawingPictures collection.

 ## Methods   

   **Parameters:**

     iDrawingPicturePath
      The path of the picture file (ex : "C:\tmp\ball.bmp") .
 
     iPositionX,iPositionY
      The drawing picture x and y coordinates, expressed in millimeters,
   with respect to the drawing view coordinate system

   **Returns:** 
    The inserted drawing picture 
 
 **Example:**
 
 The following example inserts a drawing picture from a given picture file path 
 The MyView is the active view in the active drawing sheet


   **Parameters:**

     iIndex
      The index or the name of the drawing picture to retrieve from the collection of 
   drawing pictures.
   As a numerics, this index is the rank of the drawing picture in the collection.
   The index of the first drawing picture in the collection is 1, and
   the index of the last drawing picture is Count.
   As a string, it is the name you assigned to the drawing picture using
   the 

 property  
   **Returns:** 
    The retrieved drawing picture 
 
 **Example:**
 
 This example retrieves in ThisDrawingPicture the second drawing picture,
 MyView in the drawing view collection of the active sheet
 in the active document, supposed to be a drawing document.


   **Parameters:**

     iIndex
      The index of the drawing picture to remove from
   the collection of drawing pictures.
   As a numerics, this index is the rank of the drawing picture
   in the collection.
   The index of the first drawing picture in the collection is 1, and
   the index of the last drawing picture is Count.
   As a string, it is the name you assigned to the drawing picture using
   the 

 property  
 
 **Example:**
 
 The following example removes the third drawing picture 
 in the drawing pictures collection of the active view
 of the active document, supposed to be a drawing document.


---
