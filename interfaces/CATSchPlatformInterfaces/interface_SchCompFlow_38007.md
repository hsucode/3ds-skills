# SchCompFlow (Object)

***  Manage the internal flow of a schematic component.***  

---

 ## Method Index
 
    [**AddInternalFlow**](#AddInternalFlow)
  Add an internal flow to a component.
 
    [**AddInternalFlowSpecifyGRR**](#AddInternalFlowSpecifyGRR)
  Add an internal flow to a component.
 
    [**ListInternalFlows**](#ListInternalFlows)
  List all internal flow objects of a component.
 
    [**RemoveInternalFlow**](#RemoveInternalFlow)
  Remove an internal flow from a component.

 ## Methods   

   **Parameters:**

     iLFlowCntrs
      List of connectors (2) to be connected by the flow.
   (members should be CATISchAppConnector interface pointer)
 
     oInternalFlowAdded
      Internal flow object added/created
   (CATISchInternalFlow interface pointer).

   Example:  


   **Parameters:**

     iLFlowCntrs
      List of connectors (2) to be connected by the flow.
   (members should be CATISchAppConnector interface pointer)
 
     iLOwnerImages
      List of CATISchGRRComp interface pointers
 
     oInternalFlowAdded
      Internal flow object added/created
   (CATISchInternalFlow interface pointer).

   Example:  


   **Parameters:**

     oLInternalFlow
      A list of internal flow objects 
   (members are CATISchInternalFlow interface pointers).

   Example:  


   **Parameters:**

     iInternalFlowToRemove
      Internal flow object to be removed.

   Example:  


---
