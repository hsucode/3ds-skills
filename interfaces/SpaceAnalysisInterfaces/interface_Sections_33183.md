# Sections (Object)

***   A collection of all Section objects currently managed by the application.***  

 The method GetTechnologicalObject("Sections") on the root product, allows you to retrieve this collection.---

 ## Method Index
 
    [**Add**](#Add)
  Creates a Section object which takes all products of the documents into account
 and adds it to the Sections collection.
 
    [**AddFromSel**](#AddFromSel)
  Creates a Section object which takes all products in the selection into account
 and adds it to the Sections collection.
 
    [**Item**](#Item)
  Returns a Section object using its index or its name from the Sections collection.
 
    [**Remove**](#Remove)
  Removes a Section object from the Sections collection.

 ## Methods   

   **Returns:** 
       The created Section
 
   Example:  


   **Returns:** 
       The created Section
 
   Example:  


   **Parameters:**

     iIndex
       The index or the name of the Section to retrieve from the collection of Sections.
    As a numerics, this index is the rank of the Section in the collection.
    The index of the first Section in the collection is 1, and
    the index of the last Section is Count.
    As a string, it is the name you assigned to the Section.

   Example:  


   **Parameters:**

     iIndex
       The index or the name of the Section to remove from the collection of Sections.
    As a numerics, this index is the rank of the Section in the collection.
    The index of the first Section in the collection is 1, and
    the index of the last Section is Count.
    As a string, it is the name you assigned to the Section.

   Example:  


---
