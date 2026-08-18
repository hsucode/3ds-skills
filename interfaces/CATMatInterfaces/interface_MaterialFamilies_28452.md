# MaterialFamilies (Object)

*** A collection of all the MaterialFamily objects.***  

 This collection is currently managed by a CATIAMaterialDocument object.---

 ## Method Index
 
    [**Add**](#Add)
  Adds a new material family to the MaterialFamilies collection.
 
    [**Item**](#Item)
  Returns a material family from its index in the MaterialFamilies collection.
 
    [**Remove**](#Remove)
  Removes a material family from the MaterialFamilies collection.

 ## Methods   

 **Example:**
 
 The following adds a material family to the collection 
 attached to a document.
 This document must be a 
 object. ""


   **Parameters:**

     iIndex
      The index of the material family to retrieve in the collection of
   material families.
   Compared with other collections, you cannot use the name of the
   material family as argument.

   **Returns:** 
    The retrieved material family 
 
 **Example:**
 
 The following example returns in MyMaterialFamily the sixth
 material family in the collection.


   **Parameters:**

     iIndex
      The index of the material family to remove.
   Compared with other collections, you cannot use the name of the
   material family as argument.

 **Example:**
 
 The following example removes the second material family
 in the collection attached to the active document.
 This document must be a 

 object. ""


---
