# AuxDevicesMgt (Object)

  INTERFACE :
 DNBIAAuxDevicesMgt

 DESCRIPTION
 This allows add/remove and get/set of aux devices for a robot  

---

 ## Method Index
 
    [**DefineAuxDevices**](#DefineAuxDevices)
  Add a aux device to the robot.
 
    [**GetAllAuxDevices**](#GetAllAuxDevices)
  Get all aux devices defined for the robot.
 
    [**GetAuxDevices**](#GetAuxDevices)
  Get the aux device given the the index.
 
    [**GetAuxDevicesType**](#GetAuxDevicesType)
  Get the aux device given the the index.
 
    [**GetNbAuxDevices**](#GetNbAuxDevices)
  Get the number of aux devices for the robot.
 
    [**RemoveAll**](#RemoveAll)
  Remove all the aux devices defined for the robot.
 
    [**RemoveAuxDevicesByPosition**](#RemoveAuxDevicesByPosition)
  Remove the aux device at the given index.

 ## Methods   

   **Parameters:**

     iAuxDeviceObj
      This parameter should be the device to add as aux device.
 
     iAuxDeviceType
      This parameter should be the type of aux device.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oAuxDeviceList
      This outer parameter contains list of aux devices.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iAuxDeviceNum
      This parameter should be the index of the aux device. Valid values are from 1 to nbAuxDevices.
 
     oAuxDevice
      This outer parameter contains aux device at the given index iAuxDeviceNum.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iAuxDeviceNum
      This parameter should be the index of the aux device. Valid values are from 1 to nbAuxDevices.
 
     oAuxDeviceType
      This outer parameter contains aux device type for the aux device at the given index iAuxDeviceNum.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     nbAuxDevices
      This outer parameter contains the number of aux devices.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iAuxDeviceNum
      This parameter should be the index of the aux device to be removed. 
   Valid values are from 1 to nbAuxDevices. 

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

---
