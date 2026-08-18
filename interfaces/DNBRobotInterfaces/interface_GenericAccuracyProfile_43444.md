# GenericAccuracyProfile (Object)

*** Interface to manage Generic Accuracy Profile of Robot controller.***  

 **Role**:
  This interface provides methods to get/set data  related to Accuracy
  Profile.---

 ## Method Index
 
    [**GetAccuracyType**](#GetAccuracyType)
  Get the accuracy type for the profile.
 
    [**GetAccuracyValue**](#GetAccuracyValue)
  Retrieves accuracy value of the profile.
 
    [**GetController**](#GetController)
  Retrieves controller owning the profile.
 
    [**GetFlyByMode**](#GetFlyByMode)
    Gets On/Off status of Flyby mode.
 
    [**GetName**](#GetName)
    Gets name of the Accuracy Profile.
 
    [**SetAccuracyType**](#SetAccuracyType)
  Set the accuracy type for the profile.
 
    [**SetAccuracyValue**](#SetAccuracyValue)
  Set accuracy value of the profile.
 
    [**SetFlyByMode**](#SetFlyByMode)
    Switch On/Off Flyby mode.
 
    [**SetName**](#SetName)
    Set name of the Accuracy Profile.

 ## Methods   

   **Parameters:**

     accurancy
      accurancy type to get, could be ACCURACY_TYPE_DISTANCE / ACCURACY_TYPE_SPEED

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     value
      This parameter contains accuracy value.

   **Returns:** 
      An HRESULT.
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

     oMode
        mode indicating On/Off status.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     oName
        Name of the required Accuracy Profile.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     accurancy
      accurancy type to set, could be ACCURACY_TYPE_DISTANCE / ACCURACY_TYPE_SPEED

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     value
      This parameter is percentage or absolute value, depending on accurancy type.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     iMode
        mode indicating On/Off status.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     iName
        Name of the Accuracy Profile to be set.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

---
