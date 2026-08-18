# EdgeFillet (Object)

*** Represents the edges-based fillet shape.***  

 It is the base object for constant radius edge fillets and
 variable radius edge fillets.
 
   **See also:** 
   , 

---

 ## Property Index
 
    [**EdgePropagation**](#EdgePropagation)
  Returns or sets the edge fillet propagation mode.
 
    [**EdgesToKeep**](#EdgesToKeep)
  Returns the collection of edges to keep by the edge fillet.

 ## Method Index
 
    [**AddEdgeToKeep**](#AddEdgeToKeep)
  Adds a new edge to keep by the filleting operation.
 
    [**WithdrawEdgeToKeep**](#WithdrawEdgeToKeep)
  Withdraws an edge from those kept by a filleting operation.

 ## Properties   

 **Example:**
 The following example returns in mode the edge fillet
 propagation mode of the firstEdgeFillet edge fillet,
 and then sets it to CATMinimalFilletEdgePropagation,
 so that a minimum numbers of edges will be filleted:


 **Example:**
 The following example returns in edges
 the edges to keep of the
 constant radius edge fillet firstCstEdgeFillet:


 ## Methods   

   **Parameters:**

     iEdgeToKeep
      The edge to keep by the filleting operation  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds the new edge edge
 to be kept from filleting by the constant radius edge fillet
 firstCstEdgeFillet:


   **Parameters:**

     iEdgeToWithdraw
      The edge to withdraw  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example withdraws the edge edge
 from those kept from filleting by the constant radius edge fillet
 firstCstEdgeFillet:


---
