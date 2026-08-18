# DevAnalysisSettingAtt (Object)

***   Interface to handle parameters of Infrastructure-DELMIA Infrastructure-Device Analysis Tools Options Tab page.***  

 **Role**: This interface is implemented by a component which 
 represents the controller of Device Analysis Tools Options parameter settings.
 
 - Methods to set value of each parameter xxx
 - Methods to get value of each parameter xxx
 - Methods to get information on each parameter xxx
 - Methods to lock/unlock value of each parameter xxx
 
 Here is the list of parameters to use and their meaning:
 
 - **TravelLimit**: defines what behavior you can expect when the DOF travel limits are exeeded.
 - **VelocityLimit**: defines what behavior you can expect when the DOF speed limits are exeeded.
 - **AccelLimit**: defines what behavior you can expect when the DOF acceleration limits are exeeded.
 - **CautionZone**: defines what behavior you can expect when the DOF caution zone limits are exeeded.
 - **TravelColor**: defines the highlight color to be used when the DOF travel limits are exceeded.
 - **VelocityColor**: defines the highlight color to be used when the DOF speed limits are exceeded.
 - **AccelColor**: defines the highlight color to be used when the DOF acceleration limits are exceeded.
 - **CautionColor**: defines the highlight color to be used when the DOF caution zone limits are exceeded.
 ---

 ## Property Index
 
    [**AccelColor**](#AccelColor)
  Returns or sets the AccelColor parameter.
 
    [**AccelLimit**](#AccelLimit)
  Returns or sets the AccelLimit parameter.
 
    [**CautionColor**](#CautionColor)
  Returns or sets the CautionColor parameter.
 
    [**CautionZone**](#CautionZone)
  Returns or sets the CautionZone parameter.
 
    [**ToolTipMode**](#ToolTipMode)
  Returns or sets the ToolTipMode parameter.
 
    [**TravelColor**](#TravelColor)
  Returns or sets the TravelColor parameter.
 
    [**TravelLimit**](#TravelLimit)
  Returns or sets the TravelLimit parameter.
 
    [**VelocityColor**](#VelocityColor)
  Returns or sets the VelocityColor parameter.
 
    [**VelocityLimit**](#VelocityLimit)
  Returns or sets the VelocityLimit parameter.

 ## Method Index
 
    [**GetAccelColorInfo**](#GetAccelColorInfo)
   Retrieves environment informations for the AccelColor parameter.
 
    [**GetAccelLimitInfo**](#GetAccelLimitInfo)
   Retrieves environment informations for the AccelLimit parameter.
 
    [**GetCautionColorInfo**](#GetCautionColorInfo)
   Retrieves environment informations for the CautionColor parameter.
 
    [**GetCautionZoneInfo**](#GetCautionZoneInfo)
   Retrieves environment informations for the CautionZone parameter.
 
    [**GetToolTipModeInfo**](#GetToolTipModeInfo)
   Retrieves environment informations for the ToolTipMode parameter.
 
    [**GetTravelColorInfo**](#GetTravelColorInfo)
   Retrieves environment informations for the TravelColor parameter.
 
    [**GetTravelLimitInfo**](#GetTravelLimitInfo)
   Retrieves environment informations for the TravelLimit parameter.
 
    [**GetVelocityColorInfo**](#GetVelocityColorInfo)
   Retrieves environment informations for the VelocityColor parameter.
 
    [**GetVelocityLimitInfo**](#GetVelocityLimitInfo)
   Retrieves environment informations for the VelocityLimit parameter.
 
    [**SetAccelColorLock**](#SetAccelColorLock)
  Locks or unlocks the AccelColor parameter.
 
    [**SetAccelLimitLock**](#SetAccelLimitLock)
  Locks or unlocks the AccelLimit parameter.
 
    [**SetCautionColorLock**](#SetCautionColorLock)
  Locks or unlocks the CautionColor parameter.
 
    [**SetCautionZoneLock**](#SetCautionZoneLock)
  Locks or unlocks the CautionZone parameter.
 
    [**SetToolTipModeLock**](#SetToolTipModeLock)
  Locks or unlocks the ToolTipMode parameter.
 
    [**SetTravelColorLock**](#SetTravelColorLock)
  Locks or unlocks the TravelColor parameter.
 
    [**SetTravelLimitLock**](#SetTravelLimitLock)
  Locks or unlocks the TravelLimit parameter.
 
    [**SetVelocityColorLock**](#SetVelocityColorLock)
  Locks or unlocks the VelocityColor parameter.
 
    [**SetVelocityLimitLock**](#SetVelocityLimitLock)
  Locks or unlocks the VelocityLimit parameter.

 ## Properties   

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

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
        the locking operation to be performed
     **Legal values**:
       
TRUE :   to lock the parameter.
       
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

---
