# BasicDevice (Object)

*** Interface representing a Basic Device.***  

 **Role**: This interface is used to interact with devices that are available 
 in the Device Building workbench.  This includes devices created in both V5 and D5.

The following code snippet can be used to obtain a device in a CATProduct 
 document.

""---

 ## Method Index
 
    [**GetDOFValues**](#GetDOFValues)
  Get the DOF values for the device.
 
    [**GetHomePositions**](#GetHomePositions)
  Get list of home positions of the device.
 
    [**SetHomePosition**](#SetHomePosition)
  Set home position of the device.

 ## Methods   

   **Parameters:**

     oValues
      This contains a list of the current DOF values.
   Please note that distances are measured in meters and
   angles in radians.

   Example:  


   **Parameters:**

     oHomePosList
      This outer parameter contains list of home position .    

   **Returns:** 
       An HRESULT

   **Parameters:**

     iName
      This parameter contains name of home position .    
 
     idbTrans
      This parameter contains distance data in Meters 
    or angular data in degree radian.    

   **Returns:** 
    HRESULT  indicate whether function succeed.

---
