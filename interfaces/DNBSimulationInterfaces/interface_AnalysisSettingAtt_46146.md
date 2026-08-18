# AnalysisSettingAtt (Object)

   Interface to handle parameters of DELMIA Analysis Tools Options Tab page
 **Role**: This interface is implemented by a component which 
 represents the controller of Analysis Tools Options parameter settings.  

 - Methods to set value of each parameter
 - Methods to get value of each parameter
 - Methods to get information on each parameter
 - Methods to lock/unlock value of each parameter
 ---

 ## Property Index
 
    [**AnalysisLevel**](#AnalysisLevel)
  Returns or sets the AnalysisLevel parameter.
 
    [**AnlAccelLimit**](#AnlAccelLimit)
  Returns or sets the AnlAccelLimit parameter.
 
    [**AnlCautionZone**](#AnlCautionZone)
  Returns or sets the AnlCautionZone parameter.
 
    [**AnlIOAnalysis**](#AnlIOAnalysis)
  Returns or sets the AnlIOAnalysis parameter.
 
    [**AnlIntDist**](#AnlIntDist)
  Returns or sets the AnlIntDist parameter.
 
    [**AnlIntf**](#AnlIntf)
  Returns or sets the AnlIntf parameter.
 
    [**AnlLinAccelLimit**](#AnlLinAccelLimit)
  Returns or sets the AnlLinAccelLimit parameter.
 
    [**AnlLinSpeedLimit**](#AnlLinSpeedLimit)
  Returns or sets the AnlLinSpeedLimit parameter.
 
    [**AnlMeasure**](#AnlMeasure)
  Returns or sets the AnlMeasure parameter.
 
    [**AnlRotAccelLimit**](#AnlRotAccelLimit)
  Returns or sets the AnlRotAccelLimit parameter.
 
    [**AnlRotSpeedLimit**](#AnlRotSpeedLimit)
  Returns or sets the AnlRotSpeedLimit parameter.
 
    [**AnlTravelLimit**](#AnlTravelLimit)
  Returns or sets the AnlTravelLimit parameter.
 
    [**AnlVelocityLimit**](#AnlVelocityLimit)
  Returns or sets the AnlVelocityLimit parameter.
 
    [**AskAnlMode**](#AskAnlMode)
  Returns or sets the AskAnlMode parameter.
 
    [**BeepMode**](#BeepMode)
  Returns or sets the BeepMode parameter.
 
    [**ClashColor**](#ClashColor)
  Returns or sets the ClashColor parameter.
 
    [**ClearanceColor**](#ClearanceColor)
  Returns or sets the ClearanceColor parameter.
 
    [**ColorMode**](#ColorMode)
  Returns or sets the ColorMode parameter.
 
    [**DisplayAnlStatus**](#DisplayAnlStatus)
  Returns or sets the DisplayAnlStatus parameter.
 
    [**EnableAnlMode**](#EnableAnlMode)
  Returns or sets the EnableAnlMode parameter.
 
    [**SyncAnlSpecs**](#SyncAnlSpecs)
  Returns or sets the SyncAnlSpecs parameter.
 
    [**VisualizationMode**](#VisualizationMode)
  Returns or sets the VisualizationMode parameter.
 
    [**VoxelStaticAnl**](#VoxelStaticAnl)
  Returns or sets the VoxelStaticAnl parameter.
 
    [**WhiteMode**](#WhiteMode)
  Returns or sets the WhiteMode parameter.

 ## Method Index
 
    [**GetAnalysisLevelInfo**](#GetAnalysisLevelInfo)
   Retrieves environment informations for the AnalysisLevel parameter.
 
    [**GetAnlAccelLimitInfo**](#GetAnlAccelLimitInfo)
   Retrieves environment informations for the AnlAccelLimit parameter.
 
    [**GetAnlCautionZoneInfo**](#GetAnlCautionZoneInfo)
   Retrieves environment informations for the AnlCautionZone parameter.
 
    [**GetAnlIOAnalysisInfo**](#GetAnlIOAnalysisInfo)
   Retrieves environment informations for the AnlIOAnalysis parameter.
 
    [**GetAnlIntDistInfo**](#GetAnlIntDistInfo)
   Retrieves environment informations for the AnlIntDist parameter.
 
    [**GetAnlIntfInfo**](#GetAnlIntfInfo)
   Retrieves environment informations for the AnlIntf parameter.
 
    [**GetAnlLinAccelLimitInfo**](#GetAnlLinAccelLimitInfo)
   Retrieves environment informations for the AnlLinAccelLimit parameter.
 
    [**GetAnlLinSpeedLimitInfo**](#GetAnlLinSpeedLimitInfo)
   Retrieves environment informations for the AnlLinSpeedLimit parameter.
 
    [**GetAnlMeasureInfo**](#GetAnlMeasureInfo)
   Retrieves environment informations for the AnlMeasure parameter.
 
    [**GetAnlRotAccelLimitInfo**](#GetAnlRotAccelLimitInfo)
   Retrieves environment informations for the AnlRotAccelLimit parameter.
 
    [**GetAnlRotSpeedLimitInfo**](#GetAnlRotSpeedLimitInfo)
   Retrieves environment informations for the AnlRotSpeedLimit parameter.
 
    [**GetAnlTravelLimitInfo**](#GetAnlTravelLimitInfo)
   Retrieves environment informations for the AnlTravelLimit parameter.
 
    [**GetAnlVelocityLimitInfo**](#GetAnlVelocityLimitInfo)
   Retrieves environment informations for the AnlVelocityLimit parameter.
 
    [**GetAskAnlModeInfo**](#GetAskAnlModeInfo)
   Retrieves environment informations for the AskAnlMode parameter.
 
    [**GetBeepModeInfo**](#GetBeepModeInfo)
   Retrieves environment informations for the BeepMode parameter.
 
    [**GetClashColorInfo**](#GetClashColorInfo)
   Retrieves environment informations for the ClashColor parameter.
 
    [**GetClearanceColorInfo**](#GetClearanceColorInfo)
   Retrieves environment informations for the ClearanceColor parameter.
 
    [**GetColorModeInfo**](#GetColorModeInfo)
   Retrieves environment informations for the ColorMode parameter.
 
    [**GetDisplayAnlStatusInfo**](#GetDisplayAnlStatusInfo)
   Retrieves environment informations for the DisplayAnlStatus parameter.
 
    [**GetEnableAnlModeInfo**](#GetEnableAnlModeInfo)
   Retrieves environment informations for the EnableAnlMode parameter.
 
    [**GetSyncAnlSpecsInfo**](#GetSyncAnlSpecsInfo)
   Retrieves environment informations for the SyncAnlSpecs parameter.
 
    [**GetVisualizationModeInfo**](#GetVisualizationModeInfo)
   Retrieves environment informations for the VisualizationMode parameter.
 
    [**GetVoxelStaticAnlInfo**](#GetVoxelStaticAnlInfo)
   Retrieves environment informations for the VoxelStaticAnl parameter.
 
    [**GetWhiteModeInfo**](#GetWhiteModeInfo)
   Retrieves environment informations for the WhiteMode parameter.
 
    [**SetAnalysisLevelLock**](#SetAnalysisLevelLock)
  Locks or unlocks the AnalysisLevel parameter.
 
    [**SetAnlAccelLimitLock**](#SetAnlAccelLimitLock)
  Locks or unlocks the AnlAccelLimit parameter.
 
    [**SetAnlCautionZoneLock**](#SetAnlCautionZoneLock)
  Locks or unlocks the AnlCautionZone parameter.
 
    [**SetAnlIOAnalysisLock**](#SetAnlIOAnalysisLock)
  Locks or unlocks the AnlIOAnalysis parameter.
 
    [**SetAnlIntDistLock**](#SetAnlIntDistLock)
  Locks or unlocks the AnlIntDist parameter.
 
    [**SetAnlIntfLock**](#SetAnlIntfLock)
  Locks or unlocks the AnlIntf parameter.
 
    [**SetAnlLinAccelLimitLock**](#SetAnlLinAccelLimitLock)
  Locks or unlocks the AnlLinAccelLimit parameter.
 
    [**SetAnlLinSpeedLimitLock**](#SetAnlLinSpeedLimitLock)
  Locks or unlocks the AnlLinSpeedLimit parameter.
 
    [**SetAnlMeasureLock**](#SetAnlMeasureLock)
  Locks or unlocks the AnlMeasure parameter.
 
    [**SetAnlRotAccelLimitLock**](#SetAnlRotAccelLimitLock)
  Locks or unlocks the AnlRotAccelLimit parameter.
 
    [**SetAnlRotSpeedLimitLock**](#SetAnlRotSpeedLimitLock)
  Locks or unlocks the AnlRotSpeedLimit parameter.
 
    [**SetAnlTravelLimitLock**](#SetAnlTravelLimitLock)
  Locks or unlocks the AnlTravelLimit parameter.
 
    [**SetAnlVelocityLimitLock**](#SetAnlVelocityLimitLock)
  Locks or unlocks the AnlVelocityLimit parameter.
 
    [**SetAskAnlModeLock**](#SetAskAnlModeLock)
  Locks or unlocks the AskAnlMode parameter.
 
    [**SetBeepModeLock**](#SetBeepModeLock)
  Locks or unlocks the BeepMode parameter.
 
    [**SetClashColorLock**](#SetClashColorLock)
  Locks or unlocks the ClashColor parameter.
 
    [**SetClearanceColorLock**](#SetClearanceColorLock)
  Locks or unlocks the ClearanceColor parameter.
 
    [**SetColorModeLock**](#SetColorModeLock)
  Locks or unlocks the ColorMode parameter.
 
    [**SetDisplayAnlStatusLock**](#SetDisplayAnlStatusLock)
  Locks or unlocks the DisplayAnlStatus parameter.
 
    [**SetEnableAnlModeLock**](#SetEnableAnlModeLock)
  Locks or unlocks the EnableAnlMode parameter.
 
    [**SetSyncAnlSpecsLock**](#SetSyncAnlSpecsLock)
  Locks or unlocks the SyncAnlSpecs parameter.
 
    [**SetVisualizationModeLock**](#SetVisualizationModeLock)
  Locks or unlocks the VisualizationMode parameter.
 
    [**SetVoxelStaticAnlLock**](#SetVoxelStaticAnlLock)
  Locks or unlocks the VoxelStaticAnl parameter.
 
    [**SetWhiteModeLock**](#SetWhiteModeLock)
  Locks or unlocks the WhiteMode parameter.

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
