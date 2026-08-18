# Materials (Object)

*** A collection of all the Material objects.***  

 This collection is currently managed by a  object.
---

 ## Method Index
 
    [**Add**](#Add)
  Adds a new material to the material collection.
 
    [**Item**](#Item)
  Returns a material from its index in the Material collection.
 
    [**Remove**](#Remove)
  Removes a material from the materials collection.
 
    [**SortedItem**](#SortedItem)
  Returns a material from its index in the sorted Material collection.

 ## Methods   

   **Parameters:**

     iIndex
      The index of the material to retrieve in the collection of materials.
   Compared with other collections, you cannot use the name of the
   material as argument.

   **Returns:** 
    The retrieved material 
 
 **Example:**
 
 The following example returns in MyMaterial the sixth
 material in a material collection.


   **Parameters:**

     iIndex
      The index of the material to retrieve in the sorted collection of materials.
   Compared with other collections, you cannot use the name of the
   material as argument.
 
     iMode
      The sorted mode of material collection

  Possible mode values are:
   -   0: Alphabetical order 
   -   1: Inverse alphabetical order 

   **Returns:** 
    The retrieved material

---
