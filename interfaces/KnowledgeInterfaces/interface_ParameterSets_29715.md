# ParameterSets (Object)

*** Represents a collection of parameter sets.***  

 The ParameterSet object is a neutral object that contains parameters,
 like the Parameters node in the specification tree.


 This collection is not a collection of all parameter sets of a document,
 but a collection of all parameter sets in the current parameter set.---

 ## Method Index
 
    [**CreateSet**](#CreateSet)
  Creates a set of parameters and appends it to the parameter set which corresponds to this collection.
 
    [**Item**](#Item)
  Returns a parameter set using its index or its name from the
 ParameterSets collection.

 ## Methods   

   **Parameters:**

     iIndex
      The index or the name of the parameter set to retrieve from
   the collection of parameter sets.
   As a numerics, this index is the rank of the parameter set
   in the collection.
   The index of the first parameter set in the collection is 1, and
   the index of the last parameter set is Count.
   As a string, it is the name you assigned to the parameter set using
   the 

 property . 
 **Example:**
 
 This example retrieves the parameter set named "Parameters.1" in the parameterSets
 collection:


---
