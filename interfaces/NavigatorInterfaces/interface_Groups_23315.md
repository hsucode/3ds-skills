# Groups (Object)

***   A collection of all groups currently managed by the application.***  

 The method  ("Groups") on the root product retrieves this collection.
---

 ## Method Index
 
    [**Add**](#Add)
  Creates an empty Group and adds it to the Groups Collection.
 
    [**AddFromSel**](#AddFromSel)
  Creates a Group containing all products in the selection and adds it to the Groups Collection.
 
    [**AllLeaves**](#AllLeaves)
  Returns a group which contains all the terminal nodes of the current root product.
 
    [**Item**](#Item)
  Returns a group using its index or its name from the Groups collection.
 
    [**Remove**](#Remove)
  Removes a group from the Groups collection.

 ## Methods   

   **Returns:** 
       The created group
 
   Example:  


   **Returns:** 
       The created group
 
   Example:  


   **Parameters:**

     iIndex
       The index or the name of the Group to retrieve from the collection of groups.
    As a numerics, this index is the rank of the Group in the collection.
    The index of the first Group in the collection is 1, and
    the index of the last Group is Count.
    As a string, it is the name you assigned to the Group.

   **Returns:** 
       The retrieved Group
 
   Example:  


   **Parameters:**

     iIndex
       The index or the name of the Group to retrieve from he collection of groups.
    As a numerics, this index is the rank of the Group in the collection.
    The index of the first Group in the collection is 1, and
    the index of the last Group is Count.
    As a string, it is the name you assigned to the Group.

   Example:  


---
