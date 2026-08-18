# Inertias (Object)

***   A collection of all inertia objects currently managed by the application.***  

 WARNING: this collection will be DEPRECATED in the next release. It is recommended to use the method
 GetTechnologicalObject("Inertia") on the product to analyze, to retrieve an Inertia object.---

 ## Method Index
 
    [**Add**](#Add)
  Creates an Inertia object from an object and adds it to the Inertias collection.
 
    [**Item**](#Item)
  Returns an Inertia object using its index or its name from the Inertias collection.
 
    [**Remove**](#Remove)
  Removes an Inertia object from the Inertias collection.

 ## Methods   

   **Parameters:**

     iObject
       The Object

   **Returns:** 
       The created Inertia
 
   Example:  


   **Parameters:**

     iIndex
       The index or the name of the Inertia to retrieve from the collection of inertias.
    As a numerics, this index is the rank of the Inertia in the collection.
    The index of the first Inertia in the collection is 1, and
    the index of the last Inertia is Count.
    As a string, it is the name you assigned to the Inertia.

   Example:  


   **Parameters:**

     iIndex
       The index or the name of the Inertia to remove from the collection of inertias.
    As a numerics, this index is the rank of the Inertia in the collection.
    The index of the first Inertia in the collection is 1, and
    the index of the last Inertia is Count.
    As a string, it is the name you assigned to the Inertia.

   Example:  


---
