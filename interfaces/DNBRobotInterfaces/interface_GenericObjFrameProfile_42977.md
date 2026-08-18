# GenericObjFrameProfile (Object)

*** Interface to manage Generic Object frame Profile of Robot controller.***  

 **Role**:
  This interface provides methods to get/set data  related to Object
  Profile.---

 ## Method Index
 
    [**GetController**](#GetController)
  Retrieves controller owning the profile.
 
    [**GetName**](#GetName)
    Gets name of the Object frame Profile.
 
    [**GetObjectFrame**](#GetObjectFrame)
  Retrieve the underlying x,y,z, roll, pitch, yaw of the Object Frame.
 
    [**SetName**](#SetName)
    Set name of the Object frame Profile.
 
    [**SetObjectFrame**](#SetObjectFrame)
  Set the underlying x,y,z, roll, pitch, yaw of the Object Frame.

 ## Methods   

   **Parameters:**

     oController
      This parameter contains pointer to controller.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     oName
        Name of the required Object frame Profile.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x,
      The X Coordinate.
  
     y,
      The Y Coordinate.
  
     z,
      The Z Coordinate.
  
     roll,
      The roll Coordinate.
  
     pitch,
      The pitch Coordinate.
  
     yaw,
      The yaw Coordinate.

   **Returns:** 
       an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     iName
        Name of the Object frame Profile to be set.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x,
      The X Coordinate.
  
     y,
      The Y Coordinate.
  
     z,
      The Z Coordinate.
  
     roll,
      The roll Coordinate.
  
     pitch,
      The pitch Coordinate.
  
     yaw,
      The yaw Coordinate.

   **Returns:** 
       an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

---
