# SimulationSettingAtt (Object)

   Interface to handle parameters of DELMIA Simulation Tools Options Tab page
 **Role**: This interface is implemented by a component which 
 represents the controller of Simulation Tools Options parameter settings.  

 - Methods to set value of each parameter
 - Methods to get value of each parameter
 - Methods to get information on each parameter
 - Methods to lock/unlock value of each parameter
 ---

 ## Property Index
 
    [**ASNavigationMode**](#ASNavigationMode)
  Returns or sets the ASNavigationMode setting attribute value.
 
    [**ASStepSize**](#ASStepSize)
  Returns or sets the ASStepSize setting attribute value.
 
    [**AthAnnotation**](#AthAnnotation)
  Returns or sets the AthAnnotation setting attribute value.
 
    [**AthDisableSim**](#AthDisableSim)
  Returns or sets the AthDisableSim setting attribute value.
 
    [**AthEndCondition**](#AthEndCondition)
  Returns or sets the AthEndCondition setting attribute value.
 
    [**AthHyperlink**](#AthHyperlink)
  Returns or sets the AthHyperlink setting attribute value.
 
    [**AthSelAgentDlg**](#AthSelAgentDlg)
  Returns or sets the AthSelAgentDlg setting attribute value.
 
    [**AthStateMgt**](#AthStateMgt)
  Returns or sets the AthStateMgt setting attribute value.
 
    [**AthTextMsg**](#AthTextMsg)
  Returns or sets the AthTextMsg setting attribute value.
 
    [**AthViewpoint**](#AthViewpoint)
  Returns or sets the AthViewpoint setting attribute value.
 
    [**PSCycleTime**](#PSCycleTime)
  Returns or sets the PSCycleTime setting attribute value.
 
    [**PSDynClashMode**](#PSDynClashMode)
  Returns or sets the PSDynClashMode setting attribute value.
 
    [**PSGraphicSimStep**](#PSGraphicSimStep)
  Returns or sets the PSGraphicSimStep setting attribute value.
 
    [**PSGraphicUpdate**](#PSGraphicUpdate)
  Returns or sets the PSGraphicUpdate setting attribute value.
 
    [**PVEndCondition**](#PVEndCondition)
  Returns or sets the PVEndCondition setting attribute value.
 
    [**PVStateMgt**](#PVStateMgt)
  Returns or sets the PVStateMgt setting attribute value.
 
    [**RunAnnotBehavior**](#RunAnnotBehavior)
  Returns or sets the RunAnnotBehavior setting attribute value.
 
    [**RunAnnotation**](#RunAnnotation)
  Returns or sets the RunAnnotation setting attribute value.
 
    [**RunEndCondition**](#RunEndCondition)
  Returns or sets the RunEndCondition setting attribute value.
 
    [**RunHlnkBehavior**](#RunHlnkBehavior)
  Returns or sets the RunHlnkBehavior setting attribute value.
 
    [**RunHyperlink**](#RunHyperlink)
  Returns or sets the RunHyperlink setting attribute value.
 
    [**RunPause**](#RunPause)
  Returns or sets the RunPause setting attribute value.
 
    [**RunStateMgt**](#RunStateMgt)
  Returns or sets the RunStateMgt setting attribute value.
 
    [**RunStepSize**](#RunStepSize)
  Returns or sets the RunStepSize setting attribute value.
 
    [**RunTextBehavior**](#RunTextBehavior)
  Returns or sets the RunTextBehavior setting attribute value.
 
    [**RunTextMsg**](#RunTextMsg)
  Returns or sets the RunTextMsg setting attribute value.
 
    [**RunViewpoint**](#RunViewpoint)
  Returns or sets the RunViewpoint setting attribute value.
 
    [**RunVisBehavior**](#RunVisBehavior)
  Returns or sets the RunVisBehavior setting attribute value.

 ## Method Index
 
    [**GetASNavigationModeInfo**](#GetASNavigationModeInfo)
   Retrieves environment informations for the ASNavigationMode parameter.
 
    [**GetASStepSizeInfo**](#GetASStepSizeInfo)
   Retrieves environment informations for the ASStepSize parameter.
 
    [**GetAthAnnotationInfo**](#GetAthAnnotationInfo)
   Retrieves environment informations for the AthAnnotation parameter.
 
    [**GetAthDisableSimInfo**](#GetAthDisableSimInfo)
   Retrieves environment informations for the AthDisableSim parameter.
 
    [**GetAthEndConditionInfo**](#GetAthEndConditionInfo)
   Retrieves environment informations for the AthEndCondition parameter.
 
    [**GetAthHyperlinkInfo**](#GetAthHyperlinkInfo)
   Retrieves environment informations for the AthHyperlink parameter.
 
    [**GetAthSelAgentDlgInfo**](#GetAthSelAgentDlgInfo)
   Retrieves environment informations for the AthSelAgentDlg parameter.
 
    [**GetAthStateMgtInfo**](#GetAthStateMgtInfo)
   Retrieves environment informations for the AthStateMgt parameter.
 
    [**GetAthTextMsgInfo**](#GetAthTextMsgInfo)
   Retrieves environment informations for the AthTextMsg parameter.
 
    [**GetAthViewpointInfo**](#GetAthViewpointInfo)
   Retrieves environment informations for the AthViewpoint parameter.
 
    [**GetPSCycleTimeInfo**](#GetPSCycleTimeInfo)
   Retrieves environment informations for the PSCycleTime parameter.
 
    [**GetPSDynClashModeInfo**](#GetPSDynClashModeInfo)
   Retrieves environment informations for the PSDynClashMode parameter.
 
    [**GetPSGraphicSimStepInfo**](#GetPSGraphicSimStepInfo)
   Retrieves environment informations for the PSGraphicSimStep parameter.
 
    [**GetPSGraphicUpdateInfo**](#GetPSGraphicUpdateInfo)
   Retrieves environment informations for the PSGraphicUpdate parameter.
 
    [**GetPVEndConditionInfo**](#GetPVEndConditionInfo)
   Retrieves environment informations for the PVEndCondition parameter.
 
    [**GetPVStateMgtInfo**](#GetPVStateMgtInfo)
   Retrieves environment informations for the PVStateMgt parameter.
 
    [**GetRunAnnotBehaviorInfo**](#GetRunAnnotBehaviorInfo)
   Retrieves environment informations for the RunAnnotBehavior parameter.
 
    [**GetRunAnnotationInfo**](#GetRunAnnotationInfo)
   Retrieves environment informations for the RunAnnotation parameter.
 
    [**GetRunEndConditionInfo**](#GetRunEndConditionInfo)
   Retrieves environment informations for the RunEndCondition parameter.
 
    [**GetRunHlnkBehaviorInfo**](#GetRunHlnkBehaviorInfo)
   Retrieves environment informations for the RunHlnkBehavior parameter.
 
    [**GetRunHyperlinkInfo**](#GetRunHyperlinkInfo)
   Retrieves environment informations for the RunHyperlink parameter.
 
    [**GetRunPauseInfo**](#GetRunPauseInfo)
   Retrieves environment informations for the RunPause parameter.
 
    [**GetRunStateMgtInfo**](#GetRunStateMgtInfo)
   Retrieves environment informations for the RunStateMgt parameter.
 
    [**GetRunStepSizeInfo**](#GetRunStepSizeInfo)
   Retrieves environment informations for the RunStepSize parameter.
 
    [**GetRunTextBehaviorInfo**](#GetRunTextBehaviorInfo)
   Retrieves environment informations for the RunTextBehavior parameter.
 
    [**GetRunTextMsgInfo**](#GetRunTextMsgInfo)
   Retrieves environment informations for the RunTextMsg parameter.
 
    [**GetRunViewpointInfo**](#GetRunViewpointInfo)
   Retrieves environment informations for the RunViewpoint parameter.
 
    [**GetRunVisBehaviorInfo**](#GetRunVisBehaviorInfo)
   Retrieves environment informations for the RunVisBehavior parameter.
 
    [**SetASNavigationModeLock**](#SetASNavigationModeLock)
  Locks or unlocks the ASNavigationMode parameter.
 
    [**SetASStepSizeLock**](#SetASStepSizeLock)
  Locks or unlocks the ASStepSize parameter.
 
    [**SetAthAnnotationLock**](#SetAthAnnotationLock)
  Locks or unlocks the AthAnnotation parameter.
 
    [**SetAthDisableSimLock**](#SetAthDisableSimLock)
  Locks or unlocks the AthDisableSim parameter.
 
    [**SetAthEndConditionLock**](#SetAthEndConditionLock)
  Locks or unlocks the AthEndCondition parameter.
 
    [**SetAthHyperlinkLock**](#SetAthHyperlinkLock)
  Locks or unlocks the AthHyperlink parameter.
 
    [**SetAthSelAgentDlgLock**](#SetAthSelAgentDlgLock)
  Locks or unlocks the AthSelAgentDlg parameter.
 
    [**SetAthStateMgtLock**](#SetAthStateMgtLock)
  Locks or unlocks the AthStateMgt parameter.
 
    [**SetAthTextMsgLock**](#SetAthTextMsgLock)
  Locks or unlocks the AthTextMsg parameter.
 
    [**SetAthViewpointLock**](#SetAthViewpointLock)
  Locks or unlocks the AthViewpoint parameter.
 
    [**SetPSCycleTimeLock**](#SetPSCycleTimeLock)
  Locks or unlocks the PSCycleTime parameter.
 
    [**SetPSDynClashModeLock**](#SetPSDynClashModeLock)
  Locks or unlocks the PSDynClashMode parameter.
 
    [**SetPSGraphicSimStepLock**](#SetPSGraphicSimStepLock)
  Locks or unlocks the PSGraphicSimStep parameter.
 
    [**SetPSGraphicUpdateLock**](#SetPSGraphicUpdateLock)
  Locks or unlocks the PSGraphicUpdate parameter.
 
    [**SetPVEndConditionLock**](#SetPVEndConditionLock)
  Locks or unlocks the PVEndCondition parameter.
 
    [**SetPVStateMgtLock**](#SetPVStateMgtLock)
  Locks or unlocks the PVStateMgt parameter.
 
    [**SetRunAnnotBehaviorLock**](#SetRunAnnotBehaviorLock)
  Locks or unlocks the RunAnnotBehavior parameter.
 
    [**SetRunAnnotationLock**](#SetRunAnnotationLock)
  Locks or unlocks the RunAnnotation parameter.
 
    [**SetRunEndConditionLock**](#SetRunEndConditionLock)
  Locks or unlocks the RunEndCondition parameter.
 
    [**SetRunHlnkBehaviorLock**](#SetRunHlnkBehaviorLock)
  Locks or unlocks the RunHlnkBehavior parameter.
 
    [**SetRunHyperlinkLock**](#SetRunHyperlinkLock)
  Locks or unlocks the RunHyperlink parameter.
 
    [**SetRunPauseLock**](#SetRunPauseLock)
  Locks or unlocks the RunPause parameter.
 
    [**SetRunStateMgtLock**](#SetRunStateMgtLock)
  Locks or unlocks the RunStateMgt parameter.
 
    [**SetRunStepSizeLock**](#SetRunStepSizeLock)
  Locks or unlocks the RunStepSize parameter.
 
    [**SetRunTextBehaviorLock**](#SetRunTextBehaviorLock)
  Locks or unlocks the RunTextBehavior parameter.
 
    [**SetRunTextMsgLock**](#SetRunTextMsgLock)
  Locks or unlocks the RunTextMsg parameter.
 
    [**SetRunViewpointLock**](#SetRunViewpointLock)
  Locks or unlocks the RunViewpoint parameter.
 
    [**SetRunVisBehaviorLock**](#SetRunVisBehaviorLock)
  Locks or unlocks the RunVisBehavior parameter.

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
