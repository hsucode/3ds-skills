# Optimizations (Object)

***   Represents a collection of optimization features.***  

   **See also:** 

---

 ## Method Index
 
    [**CreateConstraintsSatisfaction**](#CreateConstraintsSatisfaction)
  Returns a set of equations.
 
    [**CreateOptimization**](#CreateOptimization)
  Creates an empty optimization.
 
    [**Item**](#Item)
  Retrieves an optimization using its index or its name from the
 Optimizations collection.

 ## Methods   

   **Parameters:**

     iName
    The name of the set of equations. 
     iComment
    The comment of the set of equations. 
     iFormulaBody
    The body of the set of equations " a==b+4; c &le; 90".

   **Parameters:**

     iIndex
      The index or the name of the item (optimization or constraintSatisfaction) to retrieve from
   the collection of optimizations.
   As a numerics, this index is the rank of the item
   in the collection.
   The index of the first item in the collection is 1, and
   the index of the last item is Count.
   As a string, it is the name you assigned to the item using
   the 

 property or when changing the item name by the property panel. 
   **Returns:** 
    either the retrieved optimization or the retreived constraintSatisfaction 
 **Example:**
 
 This example retrieves the last item (optimization or constraintSatisfaction) in the optimizations
 collection. 


---
