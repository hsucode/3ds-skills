# Relation (Object)

*** Represents the relation object.***  

 It is an abstract object which is not intended to be created as such,
 but from which the check, design table, formula, rule,
 objects derive.
 
   **See also:** 
   , , , 

---

 ## Property Index
 
    [**Comment**](#Comment)
  Returns or sets the comment associated with the relation.
 
    [**Context**](#Context)
  Returns the context of the parameter.
 
    [**NbInParameters**](#NbInParameters)
  Returns the number of input parameters of the relation.
 
    [**NbOutParameters**](#NbOutParameters)
  Returns the number of output parameters of the relation.
 
    [**Value**](#Value)
  Returns the definition of the relation.

 ## Method Index
 
    [**GetInParameter**](#GetInParameter)
  Returns an input parameter of the relation.
 
    [**GetOutParameter**](#GetOutParameter)
  Returns an output parameter of the relation.
 
    [**Modify**](#Modify)
  Modifies the relation.
 
    [**Rename**](#Rename)
  Renames the relation.

 ## Properties   

 **Example:**
 
 This example retrieves the maximummass relation comment
 and displays it in a message box:


   **Returns:** 
     The context
 
   **See also:** 
   , , CATIADrawing, CATIAProcess

 **Example:**
 
 This example retrieves the maximummass relation definition
 and displays it in a message box: 


 ## Methods   

   **Parameters:**

     iIndex
    The searched input parameter index in the relation.
 **Legal values**: 1 &le; iIndex &le; 

   **Parameters:**

     iIndex
    The searched input parameter index in the relation.
 **Legal values**: 1 &le; iIndex &le; 

   **Parameters:**

     iValue
      The new relation value

   **Parameters:**

     iName
      The new relation name

---
