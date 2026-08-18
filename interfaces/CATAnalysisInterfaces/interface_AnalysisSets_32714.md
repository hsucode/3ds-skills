# AnalysisSets (Object)

***   The collection of analysis sets.***  

 ---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new analysis set and adds it to the analysis sets collection.
 
    [**AddExistingSet**](#AddExistingSet)
  Adds an existing analysis set to the analysis sets collection.
 
    [**Item**](#Item)
  Returns an analysis set using its index or its name from the analysis sets collection.
 
    [**ItemByType**](#ItemByType)
  Returns an analysis set using its type from the analysis sets collection.
 
    [**Remove**](#Remove)
  Removes a set using its index or its name from the set collection.

 ## Methods   

   **Parameters:**

     iType
    The type of the set to create.
 
     iSetType
    The category of the set for update.

   **Returns:** 
    The created Analysis Set
 
   Example:  


   **Parameters:**

     iSet
    The Existing Analysis Set.
 
     iSetType
    The category of the set for update.

   Example:  


   **Parameters:**

     iIndex
      The index or the name of the analysis set to retrieve from
   the collection of analysis sets.
   As a numerics, this index is the rank of the analysis set
   in the collection.
   The index of the first analysis set in the collection is 1, and
   the index of the last analysis set is Count.
   As a string, it is the name you assigned to the analysis set using
   the 

 property or when creating it using   the 
 method. 
     iSerachType
      The criterion of searching the set. 
 
   **Returns:** 
    The retrieved analysis set
 
   Example:  


   **Parameters:**

     iType
      The type of the set required for the search

   **Returns:** 
    The retrieved analysis set
 
   Example:  


   **Parameters:**

     iIndex
      The index or the name of the set to retrieve from
   the collection of sets.
   As a numeric, this index is the rank of the set
   in the collection. The index of the first set in the collection is 1,
   and the index of the last set is Count.
   As a string, it is the name you assigned to the set using
   the 

 property.

---
