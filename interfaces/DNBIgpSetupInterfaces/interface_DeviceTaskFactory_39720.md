# DeviceTaskFactory (Object)

*** Represents the Task Creation Factory for Devices.***  

 **Role**: Device Task Factory is the object used to create Device tasks.

The following code snippet can be used to obtain the Device Task Factory from the Device product. 

""---

 ## Method Index
 
    [**CreateDeviceTask**](#CreateDeviceTask)
  Creates a Device Task

    [**DeleteDeviceTask**](#DeleteDeviceTask)
  Removes the required Device Task.
 
    [**GetAllDeviceTasks**](#GetAllDeviceTasks)
  Retrieves the list of Device tasks.

 ## Methods   

   **Parameters:**

     iName
      The Device Task Name.
 
     oDeviceTask
      The Created Device Task.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Device Task was successfully created.
     E_FAIL 
     The Device Task creation failed.

   **Example:**
   The following example creates a Device task for a Device.


   **Parameters:**

     iDeviceTask
      The Device Task to be Removed.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Device Task could be successfully deleted.
     E_FAIL 
     The deletion of Device Task failed.

   **Example:**
   The following example deletes a device task.


   **Parameters:**

     oDeviceTaskList
      The Device Task List.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Device Task List could be successfully queried.
     E_FAIL 
     The Device Task List could not be retrieved.

   **Example:**
   The following example Retrieves the list of Device Tasks for the Device.


---
