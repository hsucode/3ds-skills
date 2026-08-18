# ArrangementRuns (Object)

***   A collection object of ArrangementRun objects.***  

 ** Role: **
 Use this collection object to manage ArrangementRun objects.---

 ## Method Index
 
    [**AddRun**](#AddRun)
  Creates an ArrangementRun and adds it to the collection.
 
    [**Item**](#Item)
  Returns the specified ArrangementRun item of the collection object.
 
    [**Remove**](#Remove)
  Removes the specified ArrangementRun object from the collection.

 ## Methods   

   **Parameters:**

     iRelAxis
      Relative Axis to be considered.
 
     iListofMathPoints
      List of points through which to route.
 
     iMathDirection
      Starting routing direction.

   **Returns:** 
      Returns the newly created ArrangementRun object and adds it to the collection.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementRun to retrieve from this collection.
   
    To retrieve a specific object by number, use the rank of the ArrangementRun in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To retrieve a specific ArrangementRun by name, use name that you assigned using
   the 

 property. 
   **Returns:** 
       The retrieved ArrangementRun object.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementRun to remove from this collection.
   
    To remove a specific object by number, use the rank of the ArrangementRun in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To remove a specific ArrangementRun by name, use name that you assigned using
   the 

 property.

---
