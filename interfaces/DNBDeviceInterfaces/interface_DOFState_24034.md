# DOFState (Object)

*** Interface representing a Basic Device from which to get DOFState.***  

 **Role**: This interface is used to interact with devices DOF state that are available 
 in the Device Building workbench.  This includes devices created in both V5 and D5.

The following code snippet can be used to obtain a device in a CATProduct 
 document.

""---

 ## Method Index
 
    [**GetDeviceDOFValues**](#GetDeviceDOFValues)
  Get the DOF values for the device.

 ## Methods   

   **Parameters:**

     oValues
      This contains a list of the current DOF values.
   Please note that distances are measured in meters and
   angles in radians.

   Example:  


---
