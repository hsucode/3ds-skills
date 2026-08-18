# ArrangementPathways (Object)

***   A collection object for ArrangementPathway objects.***  

 ** Role: ** Use this collection object to manage (create, retrieve and remmove) ArrangementPathway objects.---

 ## Method Index
 
    [**AddPathway**](#AddPathway)
  Creates an ArrangementItemReservation and adds it to the collection.
 
    [**Item**](#Item)
  Returns the specified ArrangementPathway item of the collection object.
 
    [**Remove**](#Remove)
  Removes the specified ArrangementPathway object from the collection.

 ## Methods   

   **Parameters:**

     iRelAxis
      Relative Axis to be considered.
 
     iListofMathPoints
      List of points through which to route.
 
     iMathDirection
      Starting routing direction.

   **Returns:** 
      Returns the newly created ArrangementPathway object and adds it to the collection.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementPathway to retrieve from this collection.
   
    To retrieve a specific object by number, use the rank of the ArrangementPathway in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To retrieve a specific ArrangementPathway by name, use name that you assigned using
   the 

 property. 
   **Returns:** 
       The retrieved ArrangementPathway object.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementPathway to remove from this collection.
   
    To remove a specific object by number, use the rank of the ArrangementPathway in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To remove a specific ArrangementPathway by name, use name that you assigned using
   the 

 property.

---
