# PspFunctional (Object)

*** Represents Plant Ship functional object.***  

 **Role**: To access Plant Ship Functional object information.---

 ## Property Index
 
    [**CatalogPartName**](#CatalogPartName)
  Returns catalog part name of physical object that realizes this function.
 
    [**FunctionStatus**](#FunctionStatus)
  Returns function object status.
 
    [**PartCatalogName**](#PartCatalogName)
  Returns Part catalog name of physical object that realizes this function.
 
    [**PartNumber**](#PartNumber)
  Returns part number of physical object that realizes this function.
 
    [**PartType**](#PartType)
  Returns the part type of physical object that realizes this function.
 
    [**Physicals**](#Physicals)
  Returns a list of all associated physical objects.
 
    [**Standard**](#Standard)
  Return Standard.

 ## Method Index
 
    [**GetCompatiblePartTypes**](#GetCompatiblePartTypes)
  Retrieves a list of all physical part types that are compatible with this function.
 
    [**IsOKToIntegrate**](#IsOKToIntegrate)
  Check it is OK to integrate (realize) this function with a physical part.
 
    [**IsRealized**](#IsRealized)
  Checks if the Function object is realized or not.
 
    [**IsSpecDriven**](#IsSpecDriven)
   Checks if the functional object is specification driven or not.
 
    [**ListCompatiblePartNumbers**](#ListCompatiblePartNumbers)
  Retrieves a list of compatible Part numbers and part types.

 ## Properties   

 ## Methods   

   **Parameters:**

     iuStandard
     Standard name

   **Returns:** 
     List of Compatible Part Types.
 
   Example:  


   **Returns:** 
      TRUE if ok to be integrated
 
   Example:  


   **Returns:** 
      TRUE if the object is Realized
 
   Example:  


   **Returns:** 
      TRUE if this object is specification driven.
 
   Example:  


   **Parameters:**

     iuPartType
     part type
 
     iuStandard
     Standard name
 
     iuCatalogName
     catalog name  
 
     oLPartTypes
     a list of part types
 
     oLCatalogPartNames
     List of catalog part names

   Example:  


---
