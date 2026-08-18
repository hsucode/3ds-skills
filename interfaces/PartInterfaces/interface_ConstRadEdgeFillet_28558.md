# ConstRadEdgeFillet (Object)

*** Represents the edge fillet shape with a constant radius.***  

 The resulting shape is made up of
 edge fillets built with a constant radius.---

 ## Property Index
 
    [**ObjectsToFillet**](#ObjectsToFillet)
  Returns the collection of reference elements to be filleted.
 
    [**Radius**](#Radius)
  Returns the edge fillet constant radius.

 ## Method Index
 
    [**AddObjectToFillet**](#AddObjectToFillet)
  Adds a new sub-element to be filleted.
 
    [**WithdrawObjectToFillet**](#WithdrawObjectToFillet)
  Withdraws a sub-element from those to be filleted.

 ## Properties   

 **Example:**
 The following example returns in elements
 the reference elements to be filleted of the
 constant radius edge fillet firstCstEdgeFillet:


 **Example:**
 The following example returns in radius
 the radius of the
 constant radius edge fillet firstCstEdgeFillet:


 ## Methods   

   **Parameters:**

     iObjectToFillet
      The sub-element to be filleted  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds a new geometrical element
 element
 to be filleted by the constant radius edge fillet
 firstCstEdgeFillet:


   **Parameters:**

     iObjectToWithdraw
      The sub-element to withdraw  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example withdraws the geometrical element
 element from those to be
 filleted by the constant radius edge fillet firstCstEdgeFillet:


---
