# ManufacturingMachinableArea (Object)

*** Machinable Area in Manufacturing.***  

 It is a manufacturing feature pointing design features through one or
 several machinable geometry. This manufacturing feature could be a target
 for a manufacturing activity.
 
   **See also:** 
   , 

---

 ## Property Index
 
    [**Freezed**](#Freezed)
  Returns the manufacturing machinable area freezed state.
 
    [**VisibleInMfgView**](#VisibleInMfgView)
  Returns the manufacturing machinable area visibility state.

 ## Method Index
 
    [**AddMachinableGeometry**](#AddMachinableGeometry)
  Adds a machinable geometry to the list.
 
    [**ListMachinableGeometry**](#ListMachinableGeometry)
  Retrieves the machinable geometry list.
 
    [**ListManufacturingActivityConnected**](#ListManufacturingActivityConnected)
  Retrieves the manufacturing activity connected list.
 
    [**MachinableGeometryCount**](#MachinableGeometryCount)
  Returns the machinable geometry list count.
 
    [**ManufacturingActivityConnectedCount**](#ManufacturingActivityConnectedCount)
  Returns the manufacturing activity connected list count.
 
    [**RemoveMachinableGeometry**](#RemoveMachinableGeometry)
  Removes a machinable geometry from the list.

 ## Properties   

   **Returns:** 
    oFreezed   The manufacturing machinable area freezed state
 
 **Example:**
 The following example returns in bFreezed the freezed state of
 manufacturing machinable area firstMachArea:


   **Returns:** 
    oVisibleInMfgView   The manufacturing machinable area visibility state
 
 **Example:**
 The following example returns in bVisibleInMfgView the visible state in
 the Manufacturing View of manufacturing machinable area firstMachArea:


 ## Methods   

   **Parameters:**

     iMachinableGeometry
      The machinable geometry to affect

 **Example:**
 The following example adds the machinable geometry MachGeomToAdd to 
 the manufacturing machinable area firstMachArea.


   **Parameters:**

     oListOfMachinableGeometry
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the machinable geometry list of 
 the manufacturing machinable area firstMachArea in MachinableGeometryList.


   **Parameters:**

     oListOfManufacturingActivityConnected
      The retrieved list.

   The array must be previously initialized
   using the 

 method. 
 
 **Example:**
 The following example retrieves the manufacturing activity connected list of 
 the manufacturing machinable area firstMachArea in ManufacturingActivityConnectedList.


   **Parameters:**

     oMachinableGeometryCount
      The number of machinable geometry connected to this feature

 **Example:**
 The following example retrieves the machinable geometry list count of 
 the manufacturing machinable area firstMachArea in MachinableGeometryListSize.


   **Parameters:**

     oManufacturingActivityConnectedCount
      The number of manufacturing activity pointing this feature

 **Example:**
 The following example retrieves the manufacturing activity connected list count of 
 the manufacturing machinable area firstMachArea in ManufacturingActivityConnectedListSize.


   **Parameters:**

     iMachinableGeometry
      The machinable geometry to remove

 **Example:**
 The following example removes the machinable geometry MachGeomToRemove to 
 the manufacturing machinable area firstMachArea.


---
