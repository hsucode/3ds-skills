# SfmManager (Object)

*** Services about Structure Functional Modeler applications: SFD and SDD.***  

 **Role**: To manage some services.---

 ## Method Index
 
    [**AddHull**](#AddHull)
  Add the Hull feature according to the PRM resources.
 
    [**GetAllUC1Welds**](#GetAllUC1Welds)
  Gets all UC1 Weld features in Part.
 
    [**GetHull**](#GetHull)
  Returns the Hull feature in the part.
 
    [**GetPlaneSystems**](#GetPlaneSystems)
  Returns the list of PlaneSystems in the part.
 
    [**GetReferencePlane**](#GetReferencePlane)
  Returns a reference plane in the specific PlaneSystems.
 
    [**GetSuperMembers**](#GetSuperMembers)
  Returns the list of SuperMembers in the part.
 
    [**GetSuperPlates**](#GetSuperPlates)
  Returns the list of SuperPlates in the part.
 
    [**GetSuperStiffeners**](#GetSuperStiffeners)
  Returns the list of SuperStiffeners in the part.
 
    [**GetSuperStiffenersOnFreeEdge**](#GetSuperStiffenersOnFreeEdge)
  Returns the list of SuperStiffenersOnFreeEdge in the part.
 
    [**InitResources**](#InitResources)
  Initialize environment (PRM resources).
 
    [**SynchronizeHull**](#SynchronizeHull)
  Synchronize PlaneSystems according with the PRM resources.
 
    [**SynchronizePlanes**](#SynchronizePlanes)
  Synchronize PlaneSystems according with the PRM resources.

 ## Methods   

   **Returns:** 
      `S_OK` if everything ran ok.

   **Parameters:**

     oWelds
    [out]      The retrieved UC1 Weld features.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example gets welds features in Part.


   **Returns:** 
      `S_OK` if everything ran ok.

   **Returns:** 
      `S_OK` if everything ran ok.

   **Returns:** 
      `S_OK` if everything ran ok.

---
