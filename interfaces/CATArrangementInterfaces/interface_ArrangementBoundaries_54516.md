# ArrangementBoundaries (Object)

***   A collection object for ArrangementBoundary objects.***  

 ** Role: ** This collection object is used to manage (create, retrieve and remove )ArrangementBoundary
 objects.---

 ## Method Index
 
    [**AddBoundary**](#AddBoundary)
  Creates an ArrangementBoundary and adds it to the collection.
 
    [**Item**](#Item)
  Returns the specified ArrangementBoundary item of the collection.
 
    [**Remove**](#Remove)
  Removes the specified ArrangementBoundary object from the collection.

 ## Methods   

   **Parameters:**

     iRelAxis
      Relative Axis to be considered.
 
     iListofMathPoints
      List of points through which to route.
 
     iMathDirection
      Starting routing direction.

   **Returns:** 
      The newly created ArrangementBoundary object.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementBoundary to retrieve from this collection.
   
    To retrieve a specific object by number, use the rank of the ArrangementBoundary in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To retrieve a specific ArrangementBoundary by name, use name that you assigned using
   the 

 property. 
   **Returns:** 
       The retrieved ArrangementBoundary object.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementBoundary to remove from this collection.
   
    To remove a specific object by number, use the rank of the ArrangementBoundary in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To remove a specific ArrangementBoundary by name, use name that you assigned using
   the 

 property.

---
