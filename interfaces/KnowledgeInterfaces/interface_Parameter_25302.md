# Parameter (Object)

*** Represents the parameter.***  

 It can be computed from a relation: formula, program, or check.
 It is an abstract object which is not intended to be created as such,
 but from which the integer, bolean, real, and string parameters derive.
 Here is an example to create one:

 
   **See also:** 
   , , , , , , 

---

 ## Property Index
 
    [**Comment**](#Comment)
  Returns or sets the parameter object comment.
 
    [**Context**](#Context)
  Returns the context of the parameter : a part, a product, a drafting, a process, depending where the parameter is.
 
    [**Hidden**](#Hidden)
  Returns or sets wether the parameter is hidden or should be hidden.
 
    [**IsTrueParameter**](#IsTrueParameter)
  Returns a boolean saying if the parameter is a true one (real, dimension, string, etc.
 
    [**OptionalRelation**](#OptionalRelation)
  Returns the relation that can be used to compute the parameter.
 
    [**ReadOnly**](#ReadOnly)
  Returns whether the parameter can be modified.
 
    [**Renamed**](#Renamed)
  Returns a boolean saying if the parameter is a renamed parameter or not.
 
    [**UserAccessMode**](#UserAccessMode)
  Returns the user access mode of the parameter.

 ## Method Index
 
    [**Rename**](#Rename)
  Renames the parameter.
 
    [**ValuateFromString**](#ValuateFromString)
  Valuates a parameter using a string as input.
 
    [**ValueAsString**](#ValueAsString)
  Returns the value of the parameter as a string.

 ## Properties   

 **Example:**
 
 This example checks if there is a relation to compute the
 param1 parameter, and if no relation exists, displays a
 message box:


 **Example:**
 
 This example checks if the param1 parameter can be modified,
 and if it cannot, displays a message box:


 ## Methods   

   **Parameters:**

     iName
      The new name of the parameter.
 If iName contains "Local:" prefix the rename will affect the local name.
 If not, it will affect the global name.

 **Example:**
 
 This example renames the param1 parameter
 to PartSeatbodyMinimumThickness:


   **Parameters:**

     iValue
      The value to assign to the dimension parameter

 **Example:**
 
 This example sets the value of the existing dimension parameter
 to a new value:


 **Example:**
 
 This example gets the value of the existing dimension parameter
 and shows it in a message box


---
