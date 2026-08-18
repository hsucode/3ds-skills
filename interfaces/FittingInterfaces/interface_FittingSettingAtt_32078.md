# FittingSettingAtt (Object)

   Interface to handle parameters of DMU Fitting Tools Options Tab page
 **Role**: This interface is implemented by a component which 
 represents the controller of DMU Fitting Tools Options parameter settings.  

 - Methods to set value of each parameter
 - Methods to get value of each parameter
 - Methods to get information on each parameter
 - Methods to lock/unlock value of each parameter
 ---

 ## Property Index
 
    [**AngleLimit**](#AngleLimit)
  Returns the value of the Shuttle Angle Limit parameter
 **Role**: Returns the Shuttle Angle Limit parameter

    [**ClashWhileMoving**](#ClashWhileMoving)
  Returns the Clash While Moving parameter
 **Role**: Returns the Clash Detection While Moving parameter

    [**DefaultSpeed**](#DefaultSpeed)
  Returns the Default Speed parameter
 **Role**: Returns the Default Speed parameter for a track

    [**DefaultTime**](#DefaultTime)
  Returns the Default Time parameter
 **Role**: Returns the Default Time parameter for a track

    [**MaxAngle**](#MaxAngle)
  Returns the Maximum Angle if angle limitation is being used
 **Role**: Returns the Maximum Angle if angle limitation is being used

    [**PathFinderSmooth**](#PathFinderSmooth)
  Returns the Path Finder Automatic Smooth parameter
 **Role**: Returns the Path Finder Automatic Smooth parameter

    [**TrackAutoUpdate**](#TrackAutoUpdate)
  Returns the Automatic Track Update parameter
 **Role**: Returns the Automatic Track Update parameter

    [**Vector**](#Vector)
  Returns the Vector if angle limitation is being used
 **Role**: Returns the Vector if angle limitation is being used

 ## Method Index
 
    [**GetAngleLimitInfo**](#GetAngleLimitInfo)
   Retrieves environment information for the AngleLimit parameter.
 
    [**GetClashWhileMovingInfo**](#GetClashWhileMovingInfo)
   Retrieves environment information for the AskAnlMode parameter.
 
    [**GetDefaultSpeedInfo**](#GetDefaultSpeedInfo)
   Retrieves environment information for the DefaultSpeed parameter.
 
    [**GetDefaultTimeInfo**](#GetDefaultTimeInfo)
   Retrieves environment information for the DefaultTime parameter.
 
    [**GetMaxAngleInfo**](#GetMaxAngleInfo)
   Retrieves environment information for the MaxAngle parameter.
 
    [**GetPathFinderSmoothInfo**](#GetPathFinderSmoothInfo)
   Retrieves environment information for the PathFinderSmooth parameter.
 
    [**GetTrackAutoUpdateInfo**](#GetTrackAutoUpdateInfo)
   Retrieves environment information for the TrackAutoUpdate parameter.
 
    [**GetVectorInfo**](#GetVectorInfo)
   Retrieves environment information for the VisualizationMode parameter.
 
    [**SetAngleLimitLock**](#SetAngleLimitLock)
  Locks or unlocks the AngleLimit parameter.
 
    [**SetClashWhileMovingLock**](#SetClashWhileMovingLock)
  Locks or unlocks the ClashWhileMoving parameter.
 
    [**SetDefaultSpeedLock**](#SetDefaultSpeedLock)
  Locks or unlocks the DefaultSpeed parameter.
 
    [**SetDefaultTimeLock**](#SetDefaultTimeLock)
  Locks or unlocks the DefaultTime parameter.
 
    [**SetMaxAngleLock**](#SetMaxAngleLock)
  Locks or unlocks the MaxAngle parameter.
 
    [**SetPathFinderSmoothLock**](#SetPathFinderSmoothLock)
  Locks or unlocks the PathFinderSmooth parameter.
 
    [**SetTrackAutoUpdateLock**](#SetTrackAutoUpdateLock)
  Locks or unlocks the TrackAutoUpdate parameter.
 
    [**SetVectorLock**](#SetVectorLock)
  Locks or unlocks the VisualizationMode parameter.

 ## Properties   

   **Parameters:**

     oAngleLimit
        If shuttle angle limitation is to be used.
     **Legal values**:
       
TRUE  Angle Limitation is enabled
       
FALSE Angle Limitation is disabled

   **Returns:** 
        S_OK   : if the AngleLimit value was correctly obtained
     E_FAIL : if the AngleLimit value was not correctly obtained

   **Parameters:**

     oClashWhileMoving
        If Clash Detection While Moving is to be used.
     **Legal values**:
       
TRUE  Clash Detection While Moving is enabled
       
FALSE Clash Detection While Moving is disabled
     used

   **Returns:** 
        S_OK   : if the Clash While Moving value was correctly obtained
     E_FAIL : if the Clash While Moving value was not correctly obtained

   **Parameters:**

     oDefaultSpeed
          
Will be set to the current value of the Default Speed for a track

   **Returns:** 
        S_OK   : if the Default Speed value was correctly obtained
     E_FAIL : if the Default Speed value was not correctly obtained

   **Parameters:**

     oDefaultTime
          
Will be set to the current value of the Default Time for a track

   **Returns:** 
        S_OK   : if the Default Time value was correctly obtained
     E_FAIL : if the Default Time value was not correctly obtained

   **Parameters:**

     oMaxAngle
          
Will be set to the current value of the Maximum Angle for shuttle
     angle limitation validation.

   **Returns:** 
        S_OK   : if the Max Validation value was correctly obtained
     E_FAIL : if the Max Validation value was not correctly obtained

   **Parameters:**

     oPathFinderSmooth
        If Path Finder Automatic Smooth is to be used.
     **Legal values**:
       
TRUE  Path Finder Automatic Smooth is enabled
       
FALSE Path Finder Automatic Smooth is disabled
     used

   **Returns:** 
        S_OK   : if the Path Finder Automatic Smooth value was correctly obtained
     E_FAIL : if the Path Finder Automatic Smooth value was not correctly obtained

   **Parameters:**

     oTrackAutoUpdate
        If Automatic Track Update is to be used.
     **Legal values**:
       
TRUE  Automatic Track Update is enabled
       
FALSE Automatic Track Update is disabled
     used

   **Returns:** 
        S_OK   : if the Automatic Track Update value was correctly obtained
     E_FAIL : if the Automatic Track Update value was not correctly obtained

   **Parameters:**

     oVector
        The axis that will be used for shuttle angle validation
     **Legal values**:
       
CATFittingShuttleVectorX   Along the vector X axis
       
CATFittingShuttleVectorY   Along the vector Y axis
       
CATFittingShuttleVectorZ   Along the vector Z axis

   **Returns:** 
        S_OK   : if the Vector value was correctly obtained
     E_FAIL : if the Vector value was not correctly obtained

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
