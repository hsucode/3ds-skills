# DeviceSim (Object)

*** Interface allowing simulation of a Device.***  

 **Role**: This interface is used to simulate the devices that are available 
 in the Device Building workbench.  This includes devices created in both V5 and D5.

The following code snippet can be used to obtain a device in a CATProduct 
 document.

""---

 ## Method Index
 
    [**Finalize**](#Finalize)
   Cleans the WDM world.
 
    [**GetDOFValues**](#GetDOFValues)
  Get the DOF values for the device.
 
    [**Initialize**](#Initialize)
   Initializes the WDM world.
 
    [**SetDOFValues**](#SetDOFValues)
  Set the DOF values for the device.

 ## Methods   

   **Returns:** 
     an HRESULT value.
 
   Example:  


   **Parameters:**

     iMechanism
      This inner parameter contains a handle to the mechanism
 
     oValues
      This outer parameter contains a list of the current DOF values.
   Please note that distances are measured in meters and
   angles in radians.

   **Returns:** 
     an HRESULT value.
 
   Example:  


   **Returns:** 
     an HRESULT value.
 
   Example:  


   **Parameters:**

     iValues
      This inner parameter contains a list of the DOF values to be applied. Size of iValues should
   be equal to the number of DOFs. Please note that distances are measured in meters and
   angles in radians.
 
     iMechanism
      This inner parameter contains a handle to the mechanism. For D5 devices the device itself 
   should be used as the mechanism (sample below)
 
     iIsRelative
      This inner parameter indicates if iValues is relative to the existing DOF values.
   If set to TRUE, iValues will be added to the existing values

   **Returns:** 
     an HRESULT value.
 
   Example:  


---
