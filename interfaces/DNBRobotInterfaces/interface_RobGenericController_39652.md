# RobGenericController (Object)

  INTERFACE :
 DNBIARobGenericController

 DESCRIPTION
 This allows add/remove and get/set of controller profiles  

---

 ## Method Index
 
    [**AddAccuracyProfile**](#AddAccuracyProfile)
  Add a new Accuracy Profile into controller.
 
    [**AddMotionProfile**](#AddMotionProfile)
  Add a new Motion Profile into controller.
 
    [**AddObjFrameProfile**](#AddObjFrameProfile)
  Add a new ObjFrame Profile into controller.
 
    [**AddToolProfile**](#AddToolProfile)
  Add a new Tool Profile into controller.
 
    [**GetAccuracyProfile**](#GetAccuracyProfile)
  Get Accuracy profile given name.
 
    [**GetAccuracyProfileCount**](#GetAccuracyProfileCount)
  Get number of Accuracy profiles in controller.
 
    [**GetAccuracyProfiles**](#GetAccuracyProfiles)
  Get Accuracy profiles list in controller.
 
    [**GetCurrentAccuracyProfile**](#GetCurrentAccuracyProfile)
  Get current Accuracy profile name used in controller.
 
    [**GetCurrentMotionProfile**](#GetCurrentMotionProfile)
  Get current Motion profile name used in controller.
 
    [**GetCurrentObjFrameProfile**](#GetCurrentObjFrameProfile)
  Get current ObjFrame profile name used in controller.
 
    [**GetCurrentToolProfile**](#GetCurrentToolProfile)
  Get current tool profile name used in controller.
 
    [**GetMotionProfile**](#GetMotionProfile)
  Get Motion profile given name.
 
    [**GetMotionProfileCount**](#GetMotionProfileCount)
  Get number of Motion profiles in controller.
 
    [**GetMotionProfiles**](#GetMotionProfiles)
  Get Motion profiles list in controller.
 
    [**GetName**](#GetName)
  Retreives name of the generic controller.
 
    [**GetObjFrameProfile**](#GetObjFrameProfile)
  Get ObjFrame profile given name.
 
    [**GetObjFrameProfileCount**](#GetObjFrameProfileCount)
  Get number of ObjFrame profiles in controller.
 
    [**GetObjFrameProfiles**](#GetObjFrameProfiles)
  Get ObjFrame profiles list in controller.
 
    [**GetToolProfile**](#GetToolProfile)
  Get tool profile given name.
 
    [**GetToolProfileCount**](#GetToolProfileCount)
  Get number of tool profiles in controller.
 
    [**GetToolProfiles**](#GetToolProfiles)
  Get tool profiles list in controller.
 
    [**HasAccuracyProfile**](#HasAccuracyProfile)
  Check whether given tool profile exists.
 
    [**HasMotionProfile**](#HasMotionProfile)
  Check whether given Motion profile exists.
 
    [**HasObjFrameProfile**](#HasObjFrameProfile)
  Check whether given ObjFrame profile exists.
 
    [**HasToolProfile**](#HasToolProfile)
  Check whether given tool profile exists.
 
    [**RemoveAccuracyProfile**](#RemoveAccuracyProfile)
  Remove Accuracy profile given name in controller.
 
    [**RemoveMotionProfile**](#RemoveMotionProfile)
  Remove Motion profile given name in controller.
 
    [**RemoveObjFrameProfile**](#RemoveObjFrameProfile)
  Remove ObjFrame profile given name in controller.
 
    [**RemoveToolProfile**](#RemoveToolProfile)
  Remove tool profile given name in controller.
 
    [**SetCurrentAccuracyProfile**](#SetCurrentAccuracyProfile)
  Make Accuracy profile with given name as current tool profile being used by controller.
 
    [**SetCurrentMotionProfile**](#SetCurrentMotionProfile)
  Make Motion profile with given name as current tool profile being used by controller.
 
    [**SetCurrentObjFrameProfile**](#SetCurrentObjFrameProfile)
  Make ObjFrame profile with given name as current ObjFrame profile being used by controller.
 
    [**SetCurrentToolProfile**](#SetCurrentToolProfile)
  Make tool profile with given name as current tool profile being used by controller.
 
    [**SetName**](#SetName)
  Set name of the generic controller.

 ## Methods   

   **Parameters:**

     profile
      interface pointer to Accuracy profile

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      interface pointer to Motion profile

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      interface pointer to ObjFrame profile

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      interface pointer to tool profile

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains name of the  Accuracy profile.
 
     profile
      This outer parameter contains interface pointer to Accuracy profile.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     count
      This outer parameter contains number of Accuracy profiles.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profiles
      This outer parameter contains Accuracy profile list.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      This outer parameter contains Accuracy profile name.    

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      This outer parameter contains Motion profile name.    

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      This outer parameter contains ObjFrame profile name.    

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      This outer parameter contains tool profile name.    

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains name of the  Motion profile.
 
     profile
      This outer parameter contains interface pointer to Motion profile.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     count
      This outer parameter contains number of Motion profiles.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profiles
      This outer parameter contains Motion profile list.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      name of the controller to be set.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains name of the  ObjFrame profile.
 
     profile
      This outer parameter contains interface pointer to ObjFrame profile.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     count
      This outer parameter contains number of ObjFrame profiles.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profiles
      This outer parameter contains ObjFrame profile list.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains name of the  tool profile.
 
     profile
      This outer parameter contains interface pointer to tool profile.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     count
      This outer parameter contains number of tool profiles.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profiles
      This outer parameter contains tool profile list.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains name of the Accuracy profile.
 
     flag
      This outer parameter contains whether Accuracy profile exists.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains name of the Motion profile.
 
     flag
      This outer parameter contains whether Motion profile exists.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains name of the ObjFrame profile.
 
     flag
      This outer parameter contains whether ObjFrame profile exists.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains name of the tool profile.
 
     flag
      This outer parameter contains whether tool profile exists.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains Accuracy profile name.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains Motion profile name.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains ObjFrame profile name.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      This parameter contains tool profile name.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      This parameter contains Accuracy profile name. 

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      This parameter contains Motion profile name. 

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      This parameter contains ObjFrame profile name. 

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     profile
      This parameter contains tool profile name. 

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     name
      name of the controller to be set.

   **Returns:** 
     an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

---
