# List (Object)

***   Represents a CATIAList.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Adds an item at the end of the list.
 
    [**Item**](#Item)
  Retrieves a Feature using its index or its name from the
 Features collection.
 
    [**Remove**](#Remove)
  Removes a Feature from the Features collection.
 
    [**Reorder**](#Reorder)
  Reorders an element by moving it from the current position to the target position.
 
    [**Replace**](#Replace)
  Sets an item in the list at a position.

 ## Methods   

   **Parameters:**

     iIndex
      The index or the name of the Feature to retrieve from
   the collection of Features.
   As a numerics, this index is the rank of the Feature
   in the collection.
   The index of the first Feature in the collection is 1, and
   the index of the last Feature is Count.
   As a string, it is the name you assigned to the Feature using
   the 

 property or when creating the Feature. 
   **Returns:** 
    The retrieved Feature 
 **Example:**
 
 This example retrieves the last Feature in the Features
 collection. 


   **Parameters:**

     iIndex
      The index or the name of the Feature to retrieve from
   the collection of Features.
   As a numerics, this index is the rank of the Feature
   in the collection.
   The index of the first Feature in the collection is 1, and
   the index of the last Feature is Count.
   As a string, it is the name you assigned to the Feature using
   the 

 property or when creating the Feature. 
 **Example:**
 
 This example removes the Feature named density from
 the Features collection.
