# AnalysisOutputEntities (Object)

***   The collection of analysis entities results of a set.***  

 This collection is implemented only for analysis sets. with analysis entities as Output
 (regarding to the update mechanism).---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new analysis entity and adds it to the analysis entities collection.
 
    [**Item**](#Item)
  Returns an analysis entity using its index or its name from the analysis entities collection.
 
    [**Remove**](#Remove)
  Removes a entity using its index or its name from the entity collection.

 ## Methods   

   **Parameters:**

     iType
    The type of the entity to create.

   **Returns:** 
    The created analysis entity
 
   Example:  


   **Parameters:**

     iIndex
      The index or the name of the analysis entity to retrieve from
   the collection of analysis entities.
   As a numerics, this index is the rank of the analysis entity
   in the collection.
   The index of the first analysis entity in the collection is 1, and
   the index of the last analysis entity is Count.
   As a string, it is the name you assigned to the analysis entity using
   the 

 property or when creating it using   the 
 method. 
   **Returns:** 
    The retrieved analysis entity

   **Parameters:**

     iIndex
      The index or the name of the entity to retrieve from
   the collection of entities.
   As a numeric, this index is the rank of the entity
   in the collection. The index of the first entity in the collection is 1,
   and the index of the last entity is Count.
   As a string, it is the name you assigned to the entity using
   the 

 property.

---
