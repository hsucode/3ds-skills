# AnalysisMeshLocalSpecifications (Object)

***   The interface to access a AnalysisMeshLocalSpecifications.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new local specification  and adds it to the local specification  collection.
 
    [**Remove**](#Remove)
  Removes a local specification  using its index or its name from the local specification  collection.

 ## Methods   

   **Parameters:**

     iType
    The type of mesh part to create.

   **Returns:** 
    The created local specification

   **Parameters:**

     iIndex
      The index or the name of the local specification  to retrieve from
   the collection of local specification .
   As a numeric, this index is the rank of the local specification 
   in the collection. The index of the first local specification  in the collection is 1,
   and the index of the last local specification  is Count.
   As a string, it is the name you assigned to the local specification using
   the 

 property.

---
