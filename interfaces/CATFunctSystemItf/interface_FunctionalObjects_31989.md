# FunctionalObjects (Object)

***   Interface to access a collection of FunctionalObjects.***  

---

 ## Method Index
 
    [**Create**](#Create)
  Creates a FunctionalObject.
 
    [**CreateProxy**](#CreateProxy)
  Creates a FunctionalObjectProxi.
 
    [**Delete**](#Delete)
  Deletes a FunctionalObject.
 
    [**Elem**](#Elem)
  Returns an action using its index or its name from the actions collection.

 ## Methods   

   **Parameters:**

     iIndex
      The index or the name of the action to retrieve from
   the collection of actions.
   As a numerics, this index is the rank of the action
   in the collection.
   The index of the first action in the collection is 1, and
   the index of the last action is Count.
   As a string, it is the name you assigned to the action using
   the 

 property. 
   **Returns:** 
    The retrieved action **Example:**
 
 This example retrieves in Obj1 the fifth object
 in the collection and in Obj2 the action
 named Valve.


---
