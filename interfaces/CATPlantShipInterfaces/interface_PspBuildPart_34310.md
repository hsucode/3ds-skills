# PspBuildPart (Object)

*** Represents Interface to create and modify a part.***  

 **Role**: To build and define a part.---

 ## Method Index
 
    [**ChangePartType**](#ChangePartType)
  Returns the part after changing the part type of an existing part.
 
    [**ListPartParametricAttributes**](#ListPartParametricAttributes)
    Returns the part parametric attribute names.
 
    [**NewPart**](#NewPart)
  Create a new part.
 
    [**SetPartParametricAttributes**](#SetPartParametricAttributes)
    Sets the part parametric attribute names.

 ## Methods   

   **Parameters:**

     iReferencePart
      Reference Product in CATPart document to modify.
 
     iPartType
      New part class type.
 
     iPartNumber
      New Part number.  

   **Returns:** 
      New reference Product in CATPart document
 
   Example:  


   **Parameters:**

     iRefPart
       Reference Product in new CATPart document.

   **Returns:** 
      List of parametric attribute names.

   Example:  


   **Parameters:**

     iPartType
      Part class type.
 
     iPartNumber
      Part number.

   **Returns:** 
      Retruns Reference Product pointer in new CATPart document.

   Example:  


   **Parameters:**

     iRefPart
       Reference Product in new CATPart document.
 
     iLAttributeNames
      List of parametric attribute names.

   Example:  


---
