# FixTogethers (Object)

*** A collection of all the FixTogether objects contained in the product.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new FixTogether and adds it to the FixTogethers collection.
 
    [**Item**](#Item)
  Returns a FixTogether using its index or its name from the FixTogethers
 collection.
 
    [**Remove**](#Remove)
  Removes a FixTogether from the FixTogethers collection.

 ## Methods   

   **Returns:** 
    The created FixTogether 
 **Example:**
 
 The following example creates a FixTogether newFixTogether
 in the FixTogether collection.


   **Parameters:**

     iIndex
      The index or the name of the FixTogether to retrieve from
   the collection of FixTogether.
   As a numerics, this index is the rank of the FixTogether
   in the collection.
   The index of the first FixTogether in the collection is 1, and
   the index of the last FixTogether is Count.
   As a string, it is the name you assigned to the FixTogether using
   the 

 property. 
   **Returns:** 
    The retrieved FixTogether **Example:**
 
 This example retrieves in thisFixTogether the fifth FixTogether
 in the collection and in thatFixTogether the FixTogether
 named MyFixTogether in the FixTogether collection of the product
 product.


   **Parameters:**

     iIndex
      The index or the name of the FixTogether to remove from the FixTogethers
   collection.
   As a numerics, this index is the rank of the FixTogether
   in the collection.
   The index of the first FixTogether in the collection is 1, and
   the index of the last FixTogether is Count.
   As a string, it is the name you assigned to the FixTogether using
   the 

 property. 
 
 **Example:**
 
 This example removes the last FixTogether in the collection. 


---
