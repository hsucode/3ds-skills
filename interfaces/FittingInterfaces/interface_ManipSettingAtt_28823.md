# ManipSettingAtt (Object)

   Interface to handle parameters of DMU Manip Tools Options Tab page
 **Role**: This interface is implemented by a component which 
 represents the controller of DMU Manip Tools Options parameter settings.  

 - Methods to set value of each parameter
 - Methods to get value of each parameter
 - Methods to get information on each parameter
 - Methods to lock/unlock value of each parameter
 ---

 ## Property Index
 
    [**AngleStep**](#AngleStep)
  Returns the Angle Step parameter
 **Role**: Returns the Angle Step parameter

    [**ClashMode**](#ClashMode)
  Returns the ClashMode (manipulation mode) for simulation and tracks
 **Role**: Returns the ClashMode (manipulation mode) for simulation
 and tracks

    [**ClashSound**](#ClashSound)
  Returns the Clash Sound parameter
 **Role**: Returns the Clash Sound parameter

    [**DistanceStep**](#DistanceStep)
  Returns the Distance Step parameter
 **Role**: Returns the Distance Step parameter

    [**ManipAutoInsert**](#ManipAutoInsert)
  Returns the ManipAutoInsert parameter
 **Role**: Returns the ManipAutoInsert (Automatic insert for manipulation
 mode) parameter.
 
    [**RecordMode**](#RecordMode)
  Returns the RecordMode for Auto Insert configuration 
 **Role**: Returns the RecordMode for Auto Insert configuration

    [**SnapAngleDistance**](#SnapAngleDistance)
  Returns the Snap Angle Distance parameter
 **Role**: Returns the Angle Distance parameter of the Snap Sensitivity

    [**SnapPosition**](#SnapPosition)
  Returns the Snap Position parameter
 **Role**: Returns the Position parameter of the Snap Sensitivity

 ## Method Index
 
    [**GetAngleStepInfo**](#GetAngleStepInfo)
   Retrieves environment informations for the AngleStep parameter.
 
    [**GetClashModeInfo**](#GetClashModeInfo)
   Retrieves environment informations for the ClashMode parameter.
 
    [**GetClashSoundInfo**](#GetClashSoundInfo)
   Retrieves environment informations for the ClashSound parameter.
 
    [**GetDistanceStepInfo**](#GetDistanceStepInfo)
   Retrieves environment informations for the DistanceStep parameter.
 
    [**GetManipAutoInsertInfo**](#GetManipAutoInsertInfo)
   Retrieves environment informations for the ManipAutoInsert parameter.
 
    [**GetRecordModeInfo**](#GetRecordModeInfo)
   Retrieves environment informations for the RecordMode parameter.
 
    [**GetSnapAngleDistanceInfo**](#GetSnapAngleDistanceInfo)
   Retrieves environment informations for the SnapAngleDistance parameter.
 
    [**GetSnapPositionInfo**](#GetSnapPositionInfo)
   Retrieves environment informations for the SnapPosition parameter.
 
    [**SetAngleStepLock**](#SetAngleStepLock)
  Locks or unlocks the AngleStep parameter.
 
    [**SetClashModeLock**](#SetClashModeLock)
  Locks or unlocks the ClashMode parameter.
 
    [**SetClashSoundLock**](#SetClashSoundLock)
  Locks or unlocks the ClashSound parameter.
 
    [**SetDistanceStepLock**](#SetDistanceStepLock)
  Locks or unlocks the DistanceStep parameter.
 
    [**SetManipAutoInsertLock**](#SetManipAutoInsertLock)
  Locks or unlocks the ManipAutoInsert parameter.
 
    [**SetRecordModeLock**](#SetRecordModeLock)
  Locks or unlocks the RecordMode parameter.
 
    [**SetSnapAngleDistanceLock**](#SetSnapAngleDistanceLock)
  Locks or unlocks the SnapAngleDistance parameter.
 
    [**SetSnapPositionLock**](#SetSnapPositionLock)
  Locks or unlocks the SnapPosition parameter.

 ## Properties   

   **Parameters:**

     oDefaultSpeed
          
Will be set to the current value of the Angle Step

   **Returns:** 
        S_OK   : if the Angle Step value was correctly obtained
     E_FAIL : if the Angle Step value was not correctly obtained

   **Parameters:**

     oMode
        The ClashMode (manipulation mode) for simulation and tracks
     **Legal values**:
       
CATManipClashModeNo     Clash Detection is set to OFF
       
CATManipClashModeOn     Clash Detection is set to ON
       
CATManipClashModeStop   Clash Detection is set to STOP

   **Returns:** 
        S_OK   : if the ClashMode value was correctly obtained
     E_FAIL : if the ClashMode value was not correctly obtained

   **Parameters:**

     oClashSound
        If Clash Beep feedback is to be used.
     **Legal values**:
       
TRUE  Clash Beep feedback is enabled
       
FALSE Clash Beep feedback is disabled

   **Returns:** 
        S_OK   : if the Clash Sound value was correctly obtained
     E_FAIL : if the Clash Sound value was not correctly obtained

   **Parameters:**

     oDefaultSpeed
          
Will be set to the current value of the Distance Step

   **Returns:** 
        S_OK   : if the Distance Step value was correctly obtained
     E_FAIL : if the Distance Step value was not correctly obtained

   **Parameters:**

     oManipAutoInsert
        If Automatic insert for manipulation mode is to be used.
     **Legal values**:
       
TRUE  Automatic insert for manipulation mode is enabled
       
FALSE Automatic insert for manipulation mode is disabled

   **Returns:** 
        S_OK   : if the ManipAutoInsert value was correctly obtained
     E_FAIL : if the ManipAutoInsert value was not correctly obtained

   **Parameters:**

     oMode
        The Record Mode that will be used for auto insert
     **Legal values**:
       
CATOnMouseRelease     On each mouse release
       
CATWhileMouseMoving   On specific parameters

   **Returns:** 
        S_OK   : if the RecordMode value was correctly obtained
     E_FAIL : if the RecordMode value was not correctly obtained

   **Parameters:**

     oSnapPosition
          
Will be set to the current value of the Angle Distance parameter of the 
     Snap Sensitivity

   **Returns:** 
        S_OK   : if the Snap Angle Distance value was correctly obtained
     E_FAIL : if the Snap Angle Distance value was not correctly obtained

   **Parameters:**

     oSnapPosition
          
Will be set to the current value of the Position parameter of the 
     Snap Sensitivity

   **Returns:** 
        S_OK   : if the Snap Position value was correctly obtained
     E_FAIL : if the Snap Position value was not correctly obtained

 ## Methods   

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     ioAdminLevel
          
If the parameter is locked, AdminLevel gives the administration
     level that imposes the value of the parameter.
       
If the parameter is not locked, AdminLevel gives the administration
     level that will give the value of the parameter after a reset.
 
     ioLocked
        Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
     to the administrated value.

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Returns:** 
        **Legal values**:
       
S_OK :   on Success
       
E_FAIL:  on failure

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Returns:** 
        S_OK   : if the ManipAutoInsert value was correctly obtained
     E_FAIL : if the ManipAutoInsert value was not correctly obtained

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Returns:** 
        S_OK   : if the RecordMode value was correctly obtained
     E_FAIL : if the RecordMode value was not correctly obtained

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Returns:** 
        **Legal values**:
       
S_OK :   on Success
       
E_FAIL:  on failure

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Returns:** 
        **Legal values**:
       
S_OK :   on Success
       
E_FAIL:  on failure

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Returns:** 
        **Legal values**:
       
S_OK :   on Success
       
E_FAIL:  on failure

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Returns:** 
        **Legal values**:
       
S_OK :   on Success
       
E_FAIL:  on failure

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Returns:** 
        **Legal values**:
       
S_OK :   on Success
       
E_FAIL:  on failure

---
