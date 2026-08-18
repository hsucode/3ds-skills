# OrderedGeometricalSets (Object)

*** A collection of the OrderedGeometricalSet objects.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new ordered geometrical set and adds it to the OrderedGeometricalSets collection.
 
    [**Item**](#Item)
  Returns a ordered geometrical set using its index or its name from the ordered geometrical set
 collection.

 ## Methods   

   **Returns:** 
    The created ordered geometrical set 
 **Example:**
 
 The following example creates a ordered geometrical set named newOrderedGeometricalSet
 in the ordered geometrical set collection of the rootPart part
 in the partDoc part document. NewPartBody becomes
 the in work object of partDoc.


   **Parameters:**

     iIndex
      The index or the name of the ordered geometrical set to retrieve from
   the collection of ordered geometrical sets.
   As a numerics, this index is the rank of the ordered geometrical set
   in the collection.
   The index of the first ordered geometrical set in the collection is 1, and
   the index of the last ordered geometrical set is Count.
   As a string, it is the name you assigned to the ordered geometrical set using
   the 

 property. 
   **Returns:** 
    The retrieved ordered geometrical set **Example:**
 
 This example retrieves in ThisOrderedGeometricalSet the fifth ordered geometrical set 
 in the collection and in ThatOrderedGeometricalSet the ordered geometrical set 
 named MyOrderedGeometricalSet in the ordered geometrical set collection of the partDoc
 part document.


---
