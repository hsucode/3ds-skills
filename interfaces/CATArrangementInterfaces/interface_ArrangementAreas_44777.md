# ArrangementAreas (Object)

***   A Collection object for ArrangementArea objects.***  

 ** Role:**
 Use this interface to add, retrieve and remove ArrangementArea
 objects from this collection.
 ---

 ## Method Index
 
    [**AddArea**](#AddArea)
  Creates a ArrangementArea and adds it to the collection.
 
    [**Item**](#Item)
  Returns the specified item of the collection.
 
    [**Remove**](#Remove)
  Removes the specified ArrangementArea object from the collection.

 ## Methods   

   **Parameters:**

     iRelAxis
      Relative Axis to be considered.
 
     iPosition
      Position information for the Area (rotation and location).
 
     iHeight
      Height of the Area.

   **Returns:** 
     The newly created ArrangementArea object that is also added to the collection.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementArea to retrieve from this collection.
   
    To retrieve a specific object by number, use the rank of the ArrangementArea in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To retrieve a specific ArrangementArea by name, use name that you assigned using
   the 

 property. 
   **Returns:** 
       The retrieved ArrangementArea object.

 **Example:**
 
 This example retrieves ArrangementArea, objArea1, of rank 1 under the 
  Areas  collection.


   **Parameters:**

     iIndex
      The index or the name of the ArrangementArea to remove from this collection.
   
    To remove a specific object by number, use the rank of the ArrangementArea in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To remove a specific ArrangementArea by name, use name that you assigned using
   the 

 property. 
 
 **Example:**
 
 This example removes ArrangementArea of rank 1 under the 
  Areas  collection.


---
