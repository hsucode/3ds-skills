# SchAppCompatible (Object)

***  Provide application rules of how to connect objects.***  

---

 ## Method Index
 
    [**AppIsTargetOKForInsert**](#AppIsTargetOKForInsert)
  Query whether a component (source) is compatible to be inserted into this route.
 
    [**AppIsTargetOKForPlace**](#AppIsTargetOKForPlace)
  Query whether a component (source) is compatible to be connected to "this" object 
 (the target, which can be a route or a component).
 
    [**AppIsTargetOKForRoute**](#AppIsTargetOKForRoute)
  Query whether a route of the input class type
 can be connected to "this" object (the target, which
 can be a route or a component).

 ## Methods   

   **Parameters:**

     iLCompSourceCntrs
      A list of connectors on the source component. The target (to be connected)
   is "this" route.
 
     oLSourceCntrs
      A list of compatible and available connectors on the source component (the input)
   that can be connected to the target ("this" route)
   (members are CATISchAppConnector interface pointers)
 
     oBYes
      If TRUE, the object is OK to be connected to a route.

   Example:  


   **Parameters:**

     iLCompSourceCntrs
      A list of connectors on the source component. The target (to be connected)
   is "this" component.
 
     oLOKCntrs
      A list of compatible and available connectors on "this" component (the target)
   to be connected to the source component (the input source).
   (members are CATISchAppConnector interface pointers)
 
     oBYes
      If TRUE, the object is OK to be connected to a route.

   Example:  


   **Parameters:**

     iRouteCntrClassType
      Class type of a schematic route connector.
 
     oLOKCntrs
      A list of compatible and available connectors on this object. 
   (members are CATISchAppConnector interface pointers)
 
     oBYes
      If TRUE, the object is OK to be connected to a route.

   Example:  


---
