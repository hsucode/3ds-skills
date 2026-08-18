# RRSSettingAtt (Object)

 Interface to handle parameters of IGRIP RRS Tools Options Tab page
 **Role**: This interface is implemented by a component which 
 represents the controller of IGRIP RRS Tools Options parameter settings.  

 - Methods to set value of each parameter
 - Methods to get value of each parameter
 - Methods to get information on each parameter
 - Methods to lock/unlock value of each parameter
 ---

 ## Property Index
 
    [**RCSDataLibDir**](#RCSDataLibDir)
  Gets value of "RCSDATA$LIB" parameter.
 
    [**RRS2ConnectDownloaders**](#RRS2ConnectDownloaders)
  Gets value of "RRS2ConnectDownloaders" parameter.
 
    [**RRS2ConsistencyCmdDownloaders**](#RRS2ConsistencyCmdDownloaders)
  Gets value of "RRS2ConsistencyCmdDownloaders" parameter.
 
    [**RRS2ControllerIdentifiers**](#RRS2ControllerIdentifiers)
  Gets value of "RRS2ControllerIdentifiers" parameter.
 
    [**RRS2DeleteAutoDownloadFilesAfterXfer**](#RRS2DeleteAutoDownloadFilesAfterXfer)
  Gets value of "RRS2DeleteAutoDownloadFilesAfterXfer" parameter.
 
    [**RRS2DfltControllerIdentifier**](#RRS2DfltControllerIdentifier)
  Gets value of "RRS2DfltControllerIdentifier" parameter.
 
    [**RRS2DownloadDuringConnect**](#RRS2DownloadDuringConnect)
  Gets value of "RRS2DownloadDuringConnect" parameter.
 
    [**RRS2DownloadDuringSimRun**](#RRS2DownloadDuringSimRun)
  Gets value of "RRS2DownloadDuringSimRun" parameter.
 
    [**RRS2DownloadInPartCoordinates**](#RRS2DownloadInPartCoordinates)
  Gets value of "RRS2DownloadInPartCoordinates" parameter.
 
    [**RRS2DownloadLogFileName**](#RRS2DownloadLogFileName)
  Gets value of "RRS2DownloadLogFileName" parameter.
 
    [**RRS2FreePlaySimStepSize**](#RRS2FreePlaySimStepSize)
  Gets value of "RRS2FreePlaySimStepSize" parameter.
 
    [**RRS2MainTaskProcessing**](#RRS2MainTaskProcessing)
  Gets value of "RRS2MainTaskProcessing" parameter.
 
    [**RRS2MotionPlannerActiveDuringTeachOLP**](#RRS2MotionPlannerActiveDuringTeachOLP)
  Gets value of "RRS2MotionPlannerActiveDuringTeachOLP" parameter.
 
    [**RRS2SimRunDownloaders**](#RRS2SimRunDownloaders)
  Gets value of "RRS2SimRunDownloaders" parameter.
 
    [**RRS2StopVRCWhenSimStops**](#RRS2StopVRCWhenSimStops)
  Gets value of "RRS2StopVRCWhenSimStops" parameter.
 
    [**RRS2UpdateProgramOnDownload**](#RRS2UpdateProgramOnDownload)
  Gets value of "RRS2UpdateProgramOnDownload" parameter.
 
    [**RRS2UseVRCInverseKinematics**](#RRS2UseVRCInverseKinematics)
  Gets value of "RRS2UseVRCInverseKinematics" parameter.
 
    [**RRS2UseVRCTurnLimits**](#RRS2UseVRCTurnLimits)
  Gets value of "RRS2UseVRCTurnLimits" parameter.
 
    [**RRSLibDir**](#RRSLibDir)
  Gets value of "RRS$LIB" parameter.
 
    [**RRSServerFile**](#RRSServerFile)
  Gets value of "RRS Servers File" parameter.

 ## Method Index
 
    [**AddNewRRS2ControllerIdentifier**](#AddNewRRS2ControllerIdentifier)
   Adds new controller identifier into the list represented by the 
 "RRS2ControllerIdentifiers" parameter.
 
    [**GetRCSDataLibDirInfo**](#GetRCSDataLibDirInfo)
   Retrieves environment informations for the "RCSDATA$LIB" parameter.
 
    [**GetRRS2ConnectDownloadersInfo**](#GetRRS2ConnectDownloadersInfo)
   Retrieves environment informations for the "RRS2ConnectDownloaders" 
 parameter.
 
    [**GetRRS2ConsistencyCmdDownloadersInfo**](#GetRRS2ConsistencyCmdDownloadersInfo)
   Retrieves environment informations for the "RRS2ConsistencyCmdDownloaders" 
 parameter.
 
    [**GetRRS2ControllerIdentifierAttributes**](#GetRRS2ControllerIdentifierAttributes)
   Gets various controller identifier-specific attributes associated 
 with a given controller identifier.
 
    [**GetRRS2ControllerIdentifiersInfo**](#GetRRS2ControllerIdentifiersInfo)
   Retrieves environment informations for the "RRS2ControllerIdentifiers" 
 parameter.
 
    [**GetRRS2DeleteAutoDownloadFilesAfterXferInfo**](#GetRRS2DeleteAutoDownloadFilesAfterXferInfo)
   Retrieves environment informations for the "RRS2DeleteAutoDownloadFilesAfterXfer" 
 parameter.
 
    [**GetRRS2DfltControllerIdentifierInfo**](#GetRRS2DfltControllerIdentifierInfo)
   Retrieves environment informations for the "RRS2DfltControllerIdentifier" 
 parameter.
 
    [**GetRRS2DownloadDuringConnectInfo**](#GetRRS2DownloadDuringConnectInfo)
   Retrieves environment informations for the "RRS2DownloadDuringConnect" 
 parameter.
 
    [**GetRRS2DownloadDuringSimRunInfo**](#GetRRS2DownloadDuringSimRunInfo)
   Retrieves environment informations for the "RRS2DownloadDuringSimRun" 
 parameter.
 
    [**GetRRS2DownloadInPartCoordinatesInfo**](#GetRRS2DownloadInPartCoordinatesInfo)
   Retrieves environment informations for the "RRS2DownloadInPartCoordinates" 
 parameter.
 
    [**GetRRS2DownloadLogFileNameInfo**](#GetRRS2DownloadLogFileNameInfo)
   Retrieves environment informations for the "RRS2DownloadLogFileName" 
 parameter.
 
    [**GetRRS2FreePlaySimStepSizeInfo**](#GetRRS2FreePlaySimStepSizeInfo)
   Retrieves environment informations for the "RRS2FreePlaySimStepSize" 
 parameter.
 
    [**GetRRS2MainTaskProcessingInfo**](#GetRRS2MainTaskProcessingInfo)
   Retrieves environment informations for the "RRS2MainTaskProcessing" 
 parameter.
 
    [**GetRRS2MotionPlannerActiveDuringTeachOLPInfo**](#GetRRS2MotionPlannerActiveDuringTeachOLPInfo)
   Retrieves environment informations for the "RRS2MotionPlannerActiveDuringTeachOLP" 
 parameter.
 
    [**GetRRS2SimRunDownloadersInfo**](#GetRRS2SimRunDownloadersInfo)
   Retrieves environment informations for the "RRS2SimRunDownloaders" 
 parameter.
 
    [**GetRRS2StopVRCWhenSimStopsInfo**](#GetRRS2StopVRCWhenSimStopsInfo)
   Retrieves environment informations for the "RRS2StopVRCWhenSimStops" 
 parameter.
 
    [**GetRRS2UpdateProgramOnDownloadInfo**](#GetRRS2UpdateProgramOnDownloadInfo)
   Retrieves environment informations for the "RRS2UpdateProgramOnDownload" 
 parameter.
 
    [**GetRRS2UseVRCInverseKinematicsInfo**](#GetRRS2UseVRCInverseKinematicsInfo)
   Retrieves environment informations for the "RRS2UseVRCInverseKinematics" 
 parameter.
 
    [**GetRRS2UseVRCTurnLimitsInfo**](#GetRRS2UseVRCTurnLimitsInfo)
   Retrieves environment informations for the "RRS2UseVRCTurnLimits" 
 parameter.
 
    [**GetRRSLibDirInfo**](#GetRRSLibDirInfo)
   Retrieves environment informations for the "RRS$LIB" parameter.
 
    [**GetRRSServerFileInfo**](#GetRRSServerFileInfo)
   Retrieves environment informations for the "RRS Servers File" parameter.
 
    [**SetRCSDataLibDirLock**](#SetRCSDataLibDirLock)
   Locks or unlocks the "RCSDATA$LIB" parameter.
 
    [**SetRRS2ConnectDownloadersLock**](#SetRRS2ConnectDownloadersLock)
   Locks or unlocks the "RRS2ConnectDownloaders" parameter.
 
    [**SetRRS2ConsistencyCmdDownloadersLock**](#SetRRS2ConsistencyCmdDownloadersLock)
   Locks or unlocks the "RRS2ConsistencyCmdDownloaders" parameter.
 
    [**SetRRS2ControllerIdentifiersLock**](#SetRRS2ControllerIdentifiersLock)
   Locks or unlocks the "RRS2ControllerIdentifiers" parameter.
 
    [**SetRRS2DeleteAutoDownloadFilesAfterXferLock**](#SetRRS2DeleteAutoDownloadFilesAfterXferLock)
   Locks or unlocks the "RRS2DeleteAutoDownloadFilesAfterXfer" parameter.
 
    [**SetRRS2DfltControllerIdentifierLock**](#SetRRS2DfltControllerIdentifierLock)
   Locks or unlocks the "RRS2DfltControllerIdentifier" parameter.
 
    [**SetRRS2DownloadDuringConnectLock**](#SetRRS2DownloadDuringConnectLock)
   Locks or unlocks the "RRS2DownloadDuringConnect" parameter.
 
    [**SetRRS2DownloadDuringSimRunLock**](#SetRRS2DownloadDuringSimRunLock)
   Locks or unlocks the "RRS2DownloadDuringSimRun" parameter.
 
    [**SetRRS2DownloadInPartCoordinatesLock**](#SetRRS2DownloadInPartCoordinatesLock)
   Locks or unlocks the "RRS2DownloadInPartCoordinates" parameter.
 
    [**SetRRS2DownloadLogFileNameLock**](#SetRRS2DownloadLogFileNameLock)
   Locks or unlocks the "RRS2DownloadLogFileName" parameter.
 
    [**SetRRS2FreePlaySimStepSizeLock**](#SetRRS2FreePlaySimStepSizeLock)
   Locks or unlocks the "RRS2FreePlaySimStepSize" parameter.
 
    [**SetRRS2MainTaskProcessingLock**](#SetRRS2MainTaskProcessingLock)
   Locks or unlocks the "RRS2MainTaskProcessing" parameter.
 
    [**SetRRS2MotionPlannerActiveDuringTeachOLPLock**](#SetRRS2MotionPlannerActiveDuringTeachOLPLock)
   Locks or unlocks the "RRS2MotionPlannerActiveDuringTeachOLP" parameter.
 
    [**SetRRS2SimRunDownloadersLock**](#SetRRS2SimRunDownloadersLock)
   Locks or unlocks the "RRS2SimRunDownloaders" parameter.
 
    [**SetRRS2StopVRCWhenSimStopsLock**](#SetRRS2StopVRCWhenSimStopsLock)
   Locks or unlocks the "RRS2StopVRCWhenSimStops" parameter.
 
    [**SetRRS2UpdateProgramOnDownloadLock**](#SetRRS2UpdateProgramOnDownloadLock)
   Locks or unlocks the "RRS2UpdateProgramOnDownload" parameter.
 
    [**SetRRS2UseVRCInverseKinematicsLock**](#SetRRS2UseVRCInverseKinematicsLock)
   Locks or unlocks the "RRS2UseVRCInverseKinematics" parameter.
 
    [**SetRRS2UseVRCTurnLimitsLock**](#SetRRS2UseVRCTurnLimitsLock)
   Locks or unlocks the "RRS2UseVRCTurnLimits" parameter.
 
    [**SetRRSLibDirLock**](#SetRRSLibDirLock)
  Locks or unlocks the "RRS$LIB" parameter.
 
    [**SetRRSServerFileLock**](#SetRRSServerFileLock)
  Sets value of "RRS Servers File" parameter.

 ## Properties   

   **Parameters:**

     oDataDir
   	Variable to return value in.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2ConnectDownloaders
   	Variable to return value in. Formatted as an array 
       of elements separated by ";" where each element 
       corresponds to the controller at the same position 
       in the "RRS2ControllersIdentifiers" list.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2ConsistencyCmdDownloaders
   	Variable to return value in. Formatted as an array of 
       elements separated by ";" where each element corresponds 
       to the controller at the same position in the 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2ControllerIdentifiers
          Variable to return value in. Formatted as an array of 
       elements separated by ";".

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2DeleteAutoDownloadFilesAfterXfer
   	Variable to return value in. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2DfltControllerIdentifier
   	Variable to return value in. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2DownloadDuringConnect
   	Variable to return value in. Formatted as an array of 
       elements separated by ";" where each element has a 
       value 1 for TRUE and 0 for FALSE, and 
       corresponds to the controller at the same position in the 
       "RRS2ControllersIdentifiers" list.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2DownloadDuringSimRun
   	Variable to return value in. Formatted as an array of 
       elements separated by ";" 
	where each element has a value 1 for TRUE and 0 for FALSE, and 
       corresponds to the controller at the same position in the 
       "RRS2ControllersIdentifiers" list.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2DownloadInPartCoordinates
   	Variable to return value in. Formatted as an array of 
       elements separated by ";" where each element has a 
       value 1 for TRUE and 0 for FALSE, and 
       corresponds to the controller at the same position in the 
       "RRS2ControllersIdentifiers" list.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2DownloadLogFileName
   	Variable to return value in. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2FreePlaySimStepSize
   	Variable to return value in seconds. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2MainTaskProcessing
   	Variable to return value in. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2MotionPlannerActiveDuringTeachOLP
   	Variable to return value in. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2SimRunDownloaders
   	Variable to return value in. Formatted as an array of 
       elements separated by ";" where each element corresponds 
       to the controller at the same position in the 
       "RRS2ControllersIdentifiers" list.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2StopVRCWhenSimStops
   	Variable to return value in. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2UpdateProgramOnDownload
   	Variable to return value in. Formatted as an array of 
       elements separated by ";" 
	where each element has a value 1 for TRUE and 0 for FALSE, and 
       corresponds to the controller at the same position in the 
       "RRS2ControllersIdentifiers" list.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2UseVRCInverseKinematics
   	Variable to return value in. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oRRS2UseVRCTurnLimits
   	Variable to return value in. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oLibDir
   	Variable to return value in.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     oServerFile
   	Variable to return value in.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

 ## Methods   

   **Parameters:**

     iControllerIdentifier
   	Controller Identifier to be added to the list.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	        
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     iControllerIdentifier
   	Controller Identifier whose attributes are requested.
 
     iControllerIdentifier
   	Controller Identifier whose attributes are requested.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	        
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	        
If the parameter is not locked, AdminLevel gives the 
       administration level that will give the value of the parameter 
       after a reset.
 
     ioLocked
          Indicates if the parameter has been locked.

   **Returns:** 
           Indicates if the parameter has been explicitly modified or remain
       to the administrated value.

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0 :   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Parameters:**

     iServerFile
   	New value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on Failure

---
