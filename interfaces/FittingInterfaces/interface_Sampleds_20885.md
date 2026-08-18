# Sampleds (Object)

   The collection of all the Sampled objects currently contained in the 
 current document.  

  A  object is the base type for 
 objects.
---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new Sampled object and adds it to the Sampleds collection.
 
    [**AddFromSel**](#AddFromSel)
  Creates a new Sampled from the selection and adds it to the Sampleds collection.
 
    [**Item**](#Item)
  Returns a CATIASampled object using its index from the CATIASampled
 collection.
 
    [**Remove**](#Remove)
  Removes a CATIASampled object from the CATIASampled collection.

 ## Methods   

   **Returns:** 
    The created Sampled
 
 **Example:**
 
 The following example creates a Sampled (called newSampled)
 with in the Sampleds collection.


   **Returns:** 
    The created Sampled
 
 **Example:**
 
 The following example creates a Sampled (called newSampled)
 with in the Sampleds collection.


   **Parameters:**

     iIndex
         The index of the sampled to retrieve from the collection of sampleds.
      Numerically, the index value corresponds to the rank of the sampled in
      the collection (ie. the first is 1, second is 2, ...).

   **Returns:** 
    The retrieved Sampled
 
 **Example:**
 
 The following example retrieves the second Sampled from the Sampleds collection
 of the active document.


   **Parameters:**

     iIndex
         The index of the sampled to remove from the collection of sampleds.
      Numerically, the index value corresponds to the rank of the sampled in
      the collection (ie. the first is 1, second is 2, ...).

 **Example:**
 
 The following example removes the third Sampled from the Sampleds collection 
 of the active document.


---
