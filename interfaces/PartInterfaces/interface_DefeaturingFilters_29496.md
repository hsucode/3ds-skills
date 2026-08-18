# DefeaturingFilters (Object)

*** Represents the filter collection of a defeaturing object.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new filter and adds it to the Defeaturing filters collection.
 
    [**Item**](#Item)
  Returns the filter of the Defeaturing filters collection using its index or its name.
 
    [**Remove**](#Remove)
  Removes a filter from the Defeaturing filters collection and deletes it, using its index or its name.

 ## Methods   

   **Parameters:**

     iFilterTypeToAdd
      The type of the new filter to add among :
     - "DefeaturingFilletFilter"
     - "DefeaturingHoleFilter" 
     - or any user-defined filter's type

   **Returns:** 
    oAddedFilterIndex   The added filter's index - equals to 0 if FAILED
 
 **Example:**
 The following example adds a new filter of type theFilterType to defeaturing colelction firstDefeaturingFilters and returns the index theIndex of the new filter


   **Parameters:**

     iFilterId
      The index or the name of the filter to retrieve 
   As a numerics, must be in [1;Count])

   **Returns:** 
    oFilter   The filter (see 
 for list of possible actions) 
 **Example:**
 The following example returns in myFilter the filter number theIndex of Defeaturing collection firstDefeaturingFilters:


   **Parameters:**

     iFilterId
      The index or the name of the filter to retrieve 
   As a numerics, must be in [1;Count])
 
 **Example:**
 The two following examples remove the filter number theIndex from Defeaturing collection firstDefeaturingFilters:


---
