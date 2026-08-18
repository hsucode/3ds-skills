# RobAnalysisSettingAtt (Object)

***   Interface to handle parameters of Infrastructure-DELMIA Infrastructure-Robot Analysis Tools Options Tab page.***  

 **Role**: This interface is implemented by a component which 
 represents the controller of Robot Analysis Tools Options parameter settings.
 
 - Methods to set value of each parameter xxx
 - Methods to get value of each parameter xxx
 - Methods to get information on each parameter xxx
 - Methods to lock/unlock value of each parameter xxx
 
 Here is the list of parameters to use and their meaning:
 
 - **LinSpeedLimit**: defines what behavior you can expect when the TCP linear speed limits are exeeded.
 - **RotSpeedLimit**: defines what behavior you can expect when the TCP rotational speed limits are exeeded.
 - **LinAccelLimit**: defines what behavior you can expect when the TCP linear acceleration limits are exeeded.
 - **RotAccelLimit**: defines what behavior you can expect when the TCP rotational acceleration limits are exeeded.
 - **LinSpeedColor**: defines the highlight color to be used when the TCP linear speed limits are exceeded.
 - **RotSpeedColor**: defines the highlight color to be used when the TCP rotational speed limits are exceeded.
 - **LinAccelColor**: defines the highlight color to be used when the TCP linear acceleration limits are exceeded.
 - **RotAccelColor**: defines the highlight color to be used when the TCP rotational acceleration limits are exceeded.
 - **ReachColor**: defines the highlight color to be used when the "unreachable" condition is detected.
 - **SingularColor**: defines the highlight color to be used when the "singularity" condition is detected.
 ---

 ## Property Index
 
    [**LinAccelColor**](#LinAccelColor)
  Returns or sets the LinAccelColor parameter.
 
    [**LinAccelLimit**](#LinAccelLimit)
  Returns or sets the LinAccelLimit parameter.
 
    [**LinSpeedColor**](#LinSpeedColor)
  Returns or sets the LinSpeedColor parameter.
 
    [**LinSpeedLimit**](#LinSpeedLimit)
  Returns or sets the LinSpeedLimit parameter.
 
    [**ReachColor**](#ReachColor)
  Returns or sets the ReachColor parameter.
 
    [**RotAccelColor**](#RotAccelColor)
  Returns or sets the RotAccelColor parameter.
 
    [**RotAccelLimit**](#RotAccelLimit)
  Returns or sets the RotAccelLimit parameter.
 
    [**RotSpeedColor**](#RotSpeedColor)
  Returns or sets the RotSpeedColor parameter.
 
    [**RotSpeedLimit**](#RotSpeedLimit)
  Returns or sets the RotSpeedLimit parameter.
 
    [**SingularColor**](#SingularColor)
  Returns or sets the SingularColor parameter.

 ## Method Index
 
    [**GetLinAccelColorInfo**](#GetLinAccelColorInfo)
   Retrieves environment informations for the LinAccelColor parameter.
 
    [**GetLinAccelLimitInfo**](#GetLinAccelLimitInfo)
   Retrieves environment informations for the LinAccelLimit parameter.
 
    [**GetLinSpeedColorInfo**](#GetLinSpeedColorInfo)
   Retrieves environment informations for the LinSpeedColor parameter.
 
    [**GetLinSpeedLimitInfo**](#GetLinSpeedLimitInfo)
   Retrieves environment informations for the LinSpeedLimit parameter.
 
    [**GetReachColorInfo**](#GetReachColorInfo)
   Retrieves environment informations for the ReachColor parameter.
 
    [**GetRotAccelColorInfo**](#GetRotAccelColorInfo)
   Retrieves environment informations for the RotAccelColor parameter.
 
    [**GetRotAccelLimitInfo**](#GetRotAccelLimitInfo)
   Retrieves environment informations for the RotAccelLimit parameter.
 
    [**GetRotSpeedColorInfo**](#GetRotSpeedColorInfo)
   Retrieves environment informations for the RotSpeedColor parameter.
 
    [**GetRotSpeedLimitInfo**](#GetRotSpeedLimitInfo)
   Retrieves environment informations for the RotSpeedLimit parameter.
 
    [**GetSingularColorInfo**](#GetSingularColorInfo)
   Retrieves environment informations for the SingularColor parameter.
 
    [**SetLinAccelColorLock**](#SetLinAccelColorLock)
  Locks or unlocks the LinAccelColor parameter.
 
    [**SetLinAccelLimitLock**](#SetLinAccelLimitLock)
  Locks or unlocks the LinAccelLimit parameter.
 
    [**SetLinSpeedColorLock**](#SetLinSpeedColorLock)
  Locks or unlocks the LinSpeedColor parameter.
 
    [**SetLinSpeedLimitLock**](#SetLinSpeedLimitLock)
  Locks or unlocks the LinSpeedLimit parameter.
 
    [**SetReachColorLock**](#SetReachColorLock)
  Locks or unlocks the ReachColor parameter.
 
    [**SetRotAccelColorLock**](#SetRotAccelColorLock)
  Locks or unlocks the RotAccelColor parameter.
 
    [**SetRotAccelLimitLock**](#SetRotAccelLimitLock)
  Locks or unlocks the RotAccelLimit parameter.
 
    [**SetRotSpeedColorLock**](#SetRotSpeedColorLock)
  Locks or unlocks the RotSpeedColor parameter.
 
    [**SetRotSpeedLimitLock**](#SetRotSpeedLimitLock)
  Locks or unlocks the RotSpeedLimit parameter.
 
    [**SetSingularColorLock**](#SetSingularColorLock)
  Locks or unlocks the SingularColor parameter.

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

   **Parameters:**

     iLocked
     the locking operation to be performed
  **Legal values**:
    
TRUE :   to lock the parameter.
    
FALSE:   to unlock the parameter.

---
