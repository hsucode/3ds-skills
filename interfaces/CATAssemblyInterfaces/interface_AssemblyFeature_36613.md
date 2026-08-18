# AssemblyFeature (Object)

*** Represents the AssemblyFeature object.***  

---

 ## Method Index
 
    [**AddAffectedComponent**](#AddAffectedComponent)
  Adds a component to the affected component list.
 
    [**AffectedComponentsCount**](#AffectedComponentsCount)
  Returns the affected component list count.
 
    [**ListAffectedComponents**](#ListAffectedComponents)
  Retrieves the affected component list.
 
    [**RemoveAffectedComponent**](#RemoveAffectedComponent)
  Removes a component from the affected component list.

 ## Methods   

   **Parameters:**

      iComponent
      The component to affect

 **Example:**
 The following example adds the component ProdToAffect to 
 the affected component list of the AssemblyFeature assemblyFeat.


 **Example:**
 The following example retrieves the affected component list count of 
 the AssemblyFeature assemblyFeat in affectedListSize.


   **Parameters:**

     oListOfComponents
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the affected component list of 
 the AssemblyFeature assemblyFeat in affectedList.


   **Parameters:**

      iComponent
      The affected component to remove

 **Example:**
 The following example removes the component ProdToRemove from 
 the affected component list of the AssemblyFeature assemblyFeat.


---
