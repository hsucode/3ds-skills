# Marker3Ds (Object)

***   A collection of Marker3D objects.***  

 The method  ("Marker3Ds") on the root product retrieves this collection.
---

 ## Method Index
 
    [**Add3DText**](#Add3DText)
  Creates a text marker 3D and adds it to the marker 3D collection.
 
    [**Item**](#Item)
  Returns a marker 3D using its index from the Marker3Ds collection.
 
    [**Remove**](#Remove)
  Removes a marker 3D from the Marker3Ds collection.

 ## Methods   

   **Parameters:**

     iTextCoordinates
       The coordinates of the text anchor point
    
    iTextCoordinates(0) is the X coordinate of the text anchor point
    iTextCoordinates(1) is the Y coordinate of the text anchor point
    iTextCoordinates(2) is the Z coordinate of the text anchor point

     iText
       The text
 
     iObjectCoordinates
       The coordinates of the anchor of the marker 3D on the object
    
    iObjectCoordinates(0) is the X coordinate of the object anchor point
    iObjectCoordinates(1) is the Y coordinate of the object anchor point
    iObjectCoordinates(2) is the Z coordinate of the object anchor point

     iObject
       The object which supports the text.

   **Returns:** 
       The created marker 3D
 
   Example:  


   **Parameters:**

     iIndex
       The index or the name of the marker 3D to retrieve from the collection of Marker3Ds.
    As a numerics, this index is the rank of the marker 3D in the collection.
    The index of the first Marker3D in the collection is 1, and
    the index of the last Marker3D is Count.
    As a string, it is the name you assigned to the Marker3D.

   **Returns:** 
       The retrieved marker 3D
 
   Example:  


   **Parameters:**

     iIndex
       The index or the name of the marker 3D to retrieve from the collection of Marker3Ds.
    As a numerics, this index is the rank of the marker 3D in the collection.
    The index of the first marker 3D in the collection is 1, and
    the index of the last marker 3D is Count.
    As a string, it is the name you assigned to the marker 3D.

   Example:  


---
