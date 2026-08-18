# MountManager (Object)

*** Represents the Mount Manger of a Robot.***  

 **Role**: Mount Manager is the object used to access and manage the devices
 mounted on the robot.

The following code snippet can be used to obtain the Mount Manager from the robot product. 

""---

 ## Method Index
 
    [**GetMountedDevices**](#GetMountedDevices)
    Retrieves the list of mounted devices on the Robot

    [**IsDeviceMounted**](#IsDeviceMounted)
    Checks if the device is mounted or not on a robot.
 
    [**MountDevice**](#MountDevice)
    Mounts the device on to the Robot

    [**ReMountDevice**](#ReMountDevice)
    Remounts the device on the Robot

    [**UnMountDevice**](#UnMountDevice)
    Unmounts the device from the Robot

    [**UnSetDevice**](#UnSetDevice)
    Unsets the device from the Robot

 ## Methods   

   **Parameters:**

     oDeviceList
        Retrieved list of Mounted devices

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The list of mounted devices could be successfully retrieved from the robot.
     E_FAIL 
     TThe list of mounted devices could be not be obtained from the robot

   **Example:**
   The following example retrieves the list of mounted devices on the Robot.


   **Parameters:**

     iDevice
        Device for which mount status needs to be checked
   
     iIsMounted
        Retrieved result for the mount status- Mounted(1), Not Mounted(0)

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The status could be successfully queried from the mount manager
     E_FAIL 
     The query failed.

   **Example:**
   The following example retrieves the list of mounted devices on the Robot.


   **Parameters:**

     iDevice
        The Device to mount 
   
     iToolProfileName
        Name of the Tool Profile
   
     iMountOffset
        Offset required from the mount plate of the robot to base part of the device including position and orientation.
     If a Base Tag is selected then its the  offset of MountPlate of the Robot to the Base Tag 
   
     iToolMobility
        The Tool Mobility.
   
     iToolTag
        The Tool Tag
   
     iBaseTag
        The Base Tag

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The device is successfully mounted on the Robot.
     E_FAIL 
     The device could not be mounted to the robot.

   **Example:**
   The following example mounts a device to a robot.


   **Parameters:**

     iDevice
        The device to be remount.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The device is successfully remounted on the Robot.
     E_FAIL 
     The device could not be remounted.

   **Example:**
   The following example remounts a device on a robot.


   **Parameters:**

     iDevice
        The device to be unmount.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The device is successfully unmounted from the Robot.
     E_FAIL 
     The device could not be unmounted.

   **Example:**
   The following example unmounts a device from a robot.


   **Parameters:**

     iDevice
        The device to be unset.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The device is successfully unset from the Robot.
     E_FAIL 
     The device could not be unset.

   **Example:**
   The following example unsets a device from a robot.


---
