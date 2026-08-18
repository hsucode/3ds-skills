# FreeParameters (Object)

***   Interface to access a CATIAFreeParameters.***  

---

 ## Method Index
 
    [**AddFreeParameter**](#AddFreeParameter)
  Adds a free parameter.
 
    [**Item**](#Item)
  Retrieves an optimization using its index or its name from the
 Free Parameters collection.
 
    [**RemoveFreeParameter**](#RemoveFreeParameter)
  Removes a free parameter.

 ## Methods   

   **Parameters:**

     iIndex
      The index or the name of the free parameter to retrieve from
   the collection of free parameters.
   As a numerics, this index is the rank of the free parameter
   in the collection.
   The index of the first free parameter in the collection is 1, and
   the index of the last free parameter is Count.
   As a string, it is the name you assigned to the free parameter using
   the 

 property or when changing the free parameter name by the property panel. 
   **Returns:** 
    The retrieved free parameter 
 **Example:**
 
 This example retrieves the last free parameter in the free parameters
 collection. 
