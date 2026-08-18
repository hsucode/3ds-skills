# GenericMotionProfile (Object)

*** Interface to manage Generic Motion Profile of Robot controller.***  

 **Role**:
  This interface provides methods to get/set data  related to Accuracy
  Profile.---

 ## Method Index
 
    [**GetAccelerationValue**](#GetAccelerationValue)
   Retrieves acceleration value of the Profile.
 
    [**GetAngularAccelerationValue**](#GetAngularAccelerationValue)
   Get Angular acceleration value of the Profile.
 
    [**GetAngularSpeedValue**](#GetAngularSpeedValue)
  Retrieves Angular Speed value of the Profile.
 
    [**GetController**](#GetController)
  Retrieves controller owning the profile.
 
    [**GetMotionBasis**](#GetMotionBasis)
   Retrieves motion basis of the Profile.
 
    [**GetName**](#GetName)
    Gets name of the Motion Profile.
 
    [**GetSpeedValue**](#GetSpeedValue)
   Retrieves speed value of the Profile.
 
    [**SetAccelerationValue**](#SetAccelerationValue)
   Set acceleration value of the Profile.
 
    [**SetAngularAccelerationValue**](#SetAngularAccelerationValue)
   Set Angular acceleration value of the Profile.
 
    [**SetAngularSpeedValue**](#SetAngularSpeedValue)
   Set Angular Speed value of the Profile.
 
    [**SetMotionBasis**](#SetMotionBasis)
   Set motion basis of the Profile.
 
    [**SetName**](#SetName)
    Set name of the Motion Profile.
 
    [**SetSpeedValue**](#SetSpeedValue)
   Set speed value of the Profile.

 ## Methods   

   **Parameters:**

     value
      This out parameter contains motion acceleration of the Profile.

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     value
       Percentage of max angular acceleration of robot. 
   The value is used when robot TCP rotate against a axis.    

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     value
      This out parameter contains Angular Speed of the Profile.    

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     oController
      This parameter contains pointer to controller.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     basis
      motion basis, one of following: MOTION_ABSOLUTE, MOTION_PERCENT, MOTION_TIME

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     oName
        Name of the required Motion Profile.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     value
      This out parameter contains motion speed of the Profile.

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     value
      meaning of the value is based on the motion basis:
  MOTION_ABSOLUTE	: absolute acceleration value. 
  MOTION_PERCENT	: 0-1, percent of max acceleration of the device
  MOTION_TIME		: percent of total move time used on acceleration/deceleration

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     value
       Percentage of max angular acceleration of robot. 
   The value is used when robot TCP rotate against a axis.    

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     value
      Percentage of max angular speed of robot. 
   The value is used when robot TCP rotate against a axis.

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     basis
      motion basis, one of following: MOTION_ABSOLUTE, MOTION_PERCENT, MOTION_TIME

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     iName
        Name of the Motion Profile to be set.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     value
      meaning of the value is based on the motion basis:
  MOTION_ABSOLUTE	: absolute speed value. 
  MOTION_PERCENT	: 0-1, percent of max speed of the device
  MOTION_TIME		: in seconds

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

---
