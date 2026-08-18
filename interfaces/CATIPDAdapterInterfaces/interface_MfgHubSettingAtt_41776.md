# MfgHubSettingAtt (Object)

*** Represents the Manufacturing Hub setting controller object.***  

 **Role**: The HubSettingAtt1 setting controller object deals with the setting
 attributes displayed in the PPR Hub property page.
 To access this property page:
 
  - Click the **Options** command in the **Tools** menu
  - Click + left of Digital Process for Manufacturing to unfold the workbench list   
  - Right scroll to display the property pages titles until you get **PPR Hub**
  - Click **PPR Hub**
 
 The New Elements setting controller object can be retrieved as an item of the setting controller collection
 using its name "HubSettingAtt1" as follows:

""---

 ## Property Index
 
    [**AppendContextChkB**](#AppendContextChkB)
  Retrieves (or sets, if not initialized) the AppendContextChkB attribute.
 
    [**ApplyLabelEffToAltChild**](#ApplyLabelEffToAltChild)
  Retrieves (or sets, if not initialized) the ApplyLabelEffToAltChild attribute.
 
    [**AutoLoadMfgCtx**](#AutoLoadMfgCtx)
  Retrieves (or sets, if not initialized) the AutoLoadMfgCtx parameter.
 
    [**AutoLoadSrvMfgCtx**](#AutoLoadSrvMfgCtx)
  Retrieves (or sets, if not initialized) the AutoLoadSrvMfgCtx parameter.
 
    [**AutoLoadVolCtx**](#AutoLoadVolCtx)
  Retrieves (or sets, if not initialized) the AutoLoadVolCtx parameter.
 
    [**DisableShapeRollUp**](#DisableShapeRollUp)
  Retrieves (or sets, if not initialized) the DisableShapeRollUp attribute.
 
    [**IssueRepositoryPath**](#IssueRepositoryPath)
  Retrieves (or sets, if not initialized) the IssueRepositoryPath attribute.
 
    [**LinkSendMode**](#LinkSendMode)
   Retrieves (or sets, if not initialized) the LinkSendMode attribute.
 
    [**Load3dStateAndPos**](#Load3dStateAndPos)
  Retrieves (or sets, if not initialized) the Load3dStateAndPos parameter.
 
    [**LoadAllChildProcMfgCtx**](#LoadAllChildProcMfgCtx)
  Retrieves (or sets, if not initialized) the LoadAllChildProcMfgCtx parameter.
 
    [**LoadAssocPrdResChild**](#LoadAssocPrdResChild)
  Retrieves (or sets, if not initialized) the LoadAssocPrdResChild parameter.
 
    [**LoadChildProcMfgCtx**](#LoadChildProcMfgCtx)
  Retrieves (or sets, if not initialized) the LoadChildProcMfgCtx parameter.
 
    [**LoadCtxWithFileGeometry**](#LoadCtxWithFileGeometry)
  Retrieves (or sets, if not initialized) the LoadCtxWithFileGeometry parameter.
 
    [**LoadDispMfgCtx**](#LoadDispMfgCtx)
  Retrieves (or sets, if not initialized) the LoadDispMfgCtx parameter.
 
    [**LoadDuplicatesInContextTreeChkB**](#LoadDuplicatesInContextTreeChkB)
  Retrieves (or sets, if not initialized) the LoadDuplicatesChkB attribute.
 
    [**LoadENVGeomFromENVdb**](#LoadENVGeomFromENVdb)
  Retrieves (or sets, if not initialized) the LoadENVGeomFromENVdb parameter.
 
    [**LoadFeedProcMfgCtx**](#LoadFeedProcMfgCtx)
  Retrieves (or sets, if not initialized) the LoadFeedProcMfgCtx parameter.
 
    [**LoadMfgAssmbly**](#LoadMfgAssmbly)
  Retrieves (or sets, if not initialized) the LoadMfgAssmbly parameter.
 
    [**LoadMfgKits**](#LoadMfgKits)
  Retrieves (or sets, if not initialized) the LoadMfgKits parameter.
 
    [**LoadPSSData**](#LoadPSSData)
  Retrieves (or sets, if not initialized) the LoadPSSData attribute.
 
    [**LoadPrdResUserAttribs**](#LoadPrdResUserAttribs)
  Retrieves (or sets, if not initialized) the LoadPrdResUserAttribs parameter.
 
    [**LoadResGeo**](#LoadResGeo)
  Retrieves (or sets, if not initialized) the LoadResGeo parameter.
 
    [**LoadUnconstrainedMfgCtx**](#LoadUnconstrainedMfgCtx)
  Retrieves (or sets, if not initialized) the LoadUnconstrainedMfgCtx parameter.
 
    [**LockAssignedPrdOnLoad**](#LockAssignedPrdOnLoad)
  Retrieves (or sets, if not initialized) the LockAssignedPrdOnLoad parameter.
 
    [**MailClientLaunchMode**](#MailClientLaunchMode)
   Retrieves (or sets, if not initialized) the MailClientLaunchMode attribute.
 
    [**MfgCtxPrevProcRelationType**](#MfgCtxPrevProcRelationType)
  Retrieves the MfgCtxPrevProcRelationType parameter
 
 The valid integer values (0,1) define the type of 
 Process Traversal Relations to consider while computing Manufacturing Context
 
    [**OnlyLoadCtxWithGeometry**](#OnlyLoadCtxWithGeometry)
  Retrieves (or sets, if not initialized) the OnlyLoadCtxWithGeometry parameter.
 
    [**OpenModeForLoad**](#OpenModeForLoad)
  Retrieves (or sets, if not initialized) the OpenModeForLoad attribute.
 
    [**PackAndGoRepositoryPath**](#PackAndGoRepositoryPath)
  Retrieves (or sets, if not initialized) the PackAndGoRepositoryPath attribute.
 
    [**PostLoadScriptOption**](#PostLoadScriptOption)
  Retrieves (or sets, if not initialized) the PostLoadScriptOption attribute.
 
    [**PostLoadScriptPath**](#PostLoadScriptPath)
  Retrieves (or sets, if not initialized) the PostLoadScriptPath attribute.
 
    [**PostLoadVBAModule**](#PostLoadVBAModule)
  Retrieves (or sets, if not initialized) the PostLoadVBAModule attribute.
 
    [**PrevProcParseTypeForMfgCtx**](#PrevProcParseTypeForMfgCtx)
  Retrieves or sets the PrevProcParseTypeForMfgCtx parameter.
 
    [**ProcProdRelations**](#ProcProdRelations)
  Retrieves (or sets, if not initialized) the ProcProdRelations attribute.
 
    [**ProcResRelations**](#ProcResRelations)
  Retrieves (or sets, if not initialized) the ProcResRelations attribute.
 
    [**RmvNotAssgnPrdResOnSync**](#RmvNotAssgnPrdResOnSync)
  Retrieves (or sets, if not initialized) the RmvNotAssgnPrdResOnSync parameter.
 
    [**SaveControlFlowInPROMode**](#SaveControlFlowInPROMode)
  Retrieves (or sets, if not initialized) the SaveControlFlowInPROMode attribute.
 
    [**SavePPRNoDetailing**](#SavePPRNoDetailing)
  Returns (or sets, if not initialized) the SavePPRNoDetailing parameter.
 
    [**SaveRelationToUnExposedPart**](#SaveRelationToUnExposedPart)
  Returns (or sets, if not initialized) the SaveRelationToUnExposedPart parameter.
 
    [**SaveShowEffctvtPanel**](#SaveShowEffctvtPanel)
  Retrieves (or sets, if not initialized) the SaveShowEffctvtPanel parameter.
 
    [**SaveV5CalcTime**](#SaveV5CalcTime)
  Returns (or sets, if not initialized) the SaveV5CalcTime parameter.
 
    [**ShowOnlyFilteredObjects**](#ShowOnlyFilteredObjects)
  Retrieves (or sets, if not initialized) the ShowOnlyFilteredObjects attribute.

 ## Method Index
 
    [**GetAppendContextChkBInfo**](#GetAppendContextChkBInfo)
   Retrieves environment informations for the AppendContextChkB parameter.
 
    [**GetApplyLabelEffToAltChildInfo**](#GetApplyLabelEffToAltChildInfo)
   Retrieves environment informations for the ApplyLabelEffToAltChild parameter.
 
    [**GetAutoLoadMfgCtxInfo**](#GetAutoLoadMfgCtxInfo)
   Retrieves environment informations for the AutoLoadMfgCtx parameter.
 
    [**GetAutoLoadSrvMfgCtxInfo**](#GetAutoLoadSrvMfgCtxInfo)
   Retrieves environment informations for the AutoLoadSrvMfgCtx parameter.
 
    [**GetAutoLoadVolCtxInfo**](#GetAutoLoadVolCtxInfo)
   Retrieves environment informations for the AutoLoadVolCtx parameter.
 
    [**GetDisableShapeRollUpInfo**](#GetDisableShapeRollUpInfo)
   Retrieves environment informations for the DisableShapeRollUp parameter.
 
    [**GetIssueRepositoryPathInfo**](#GetIssueRepositoryPathInfo)
  Retrieves the state of the IssueRepositoryPath parameter.
 
    [**GetLinkSendModeInfo**](#GetLinkSendModeInfo)
  Retrieves the state of the LinkSendMode parameter.
 
    [**GetLoad3dStateAndPosInfo**](#GetLoad3dStateAndPosInfo)
   Retrieves environment informations for the Load3dStateAndPos parameter.
 
    [**GetLoadAllChildProcMfgCtxInfo**](#GetLoadAllChildProcMfgCtxInfo)
   Retrieves environment informations for the LoadAllChildProcMfgCtx parameter.
 
    [**GetLoadAssocPrdResChildInfo**](#GetLoadAssocPrdResChildInfo)
   Retrieves environment informations for the LoadAssocPrdResChild parameter.
 
    [**GetLoadChildProcMfgCtxInfo**](#GetLoadChildProcMfgCtxInfo)
   Retrieves environment informations for the LoadChildProcMfgCtx parameter.
 
    [**GetLoadCtxWithFileGeometryInfo**](#GetLoadCtxWithFileGeometryInfo)
   Retrieves environment informations for the LoadCtxWithFileGeometry parameter.
 
    [**GetLoadDispMfgCtxInfo**](#GetLoadDispMfgCtxInfo)
   Retrieves environment informations for the LoadDispMfgCtx parameter.
 
    [**GetLoadDuplicatesInContextTreeChkBInfo**](#GetLoadDuplicatesInContextTreeChkBInfo)
   Retrieves environment informations for the LoadDuplicatesChkB parameter.
 
    [**GetLoadENVGeomFromENVdbInfo**](#GetLoadENVGeomFromENVdbInfo)
   Retrieves environment informations for the LoadENVGeomFromENVdb parameter.
 
    [**GetLoadFeedProcMfgCtxInfo**](#GetLoadFeedProcMfgCtxInfo)
   Retrieves environment informations for the LoadFeedProcMfgCtx parameter.
 
    [**GetLoadMfgAssmblyInfo**](#GetLoadMfgAssmblyInfo)
   Retrieves environment informations for the LoadMfgAssmbly parameter.
 
    [**GetLoadMfgKitsInfo**](#GetLoadMfgKitsInfo)
   Retrieves environment informations for the LoadMfgKits parameter.
 
    [**GetLoadPSSDataInfo**](#GetLoadPSSDataInfo)
   Retrieves environment informations for the LoadPSSData parameter.
 
    [**GetLoadPrdResUserAttribsInfo**](#GetLoadPrdResUserAttribsInfo)
   Retrieves environment informations for the LoadPrdResUserAttribs parameter.
 
    [**GetLoadResGeoInfo**](#GetLoadResGeoInfo)
   Retrieves environment informations for the LoadResGeo parameter.
 
    [**GetLoadUnconstrainedMfgCtxInfo**](#GetLoadUnconstrainedMfgCtxInfo)
   Retrieves environment informations for the LoadUnconstrainedMfgCtx parameter.
 
    [**GetLockAssignedPrdOnLoadInfo**](#GetLockAssignedPrdOnLoadInfo)
   Retrieves environment informations for the LockAssignedPrdOnLoad parameter.
 
    [**GetMailClientLaunchModeInfo**](#GetMailClientLaunchModeInfo)
  Retrieves the state of the MailClientLaunchMode parameter.
 
    [**GetMfgCtxPrevProcRelationTypeInfo**](#GetMfgCtxPrevProcRelationTypeInfo)
  Retrieves environment information for the MfgCtxPrevProcRelationType parameter
 **Role**:Retrieves the state of the MfgCtxPrevProcRelationType parameter 
 in the current environment.
 
    [**GetOnlyLoadCtxWithGeometryInfo**](#GetOnlyLoadCtxWithGeometryInfo)
   Retrieves environment informations for the OnlyLoadCtxWithGeometry parameter.
 
    [**GetOpenModeForLoadInfo**](#GetOpenModeForLoadInfo)
   Retrieves environment informations for the OpenModeForLoad parameter.
 
    [**GetPackAndGoRepositoryPathInfo**](#GetPackAndGoRepositoryPathInfo)
  Retrieves the state of the PackAndGoRepositoryPath parameter.
 
    [**GetPostLoadScriptOptionInfo**](#GetPostLoadScriptOptionInfo)
   Retrieves environment informations for the PostLoadScriptOption parameter.
 
    [**GetPostLoadScriptPathInfo**](#GetPostLoadScriptPathInfo)
  Retrieves the state of the PostLoadScriptPath parameter.
 
    [**GetPostLoadVBAModuleInfo**](#GetPostLoadVBAModuleInfo)
  Retrieves the state of the PostLoadVBAModule parameter.
 
    [**GetPrevProcParseTypeForMfgCtxInfo**](#GetPrevProcParseTypeForMfgCtxInfo)
   Retrieves environment informations for the PrevProcParseTypeForMfgCtx parameter.
 
    [**GetProcProdRelationsInfo**](#GetProcProdRelationsInfo)
   Retrieves environment informations for the ProcProdRelations parameter.
 
    [**GetProcResRelationsInfo**](#GetProcResRelationsInfo)
   Retrieves environment informations for the ProcResRelations parameter.
 
    [**GetRmvNotAssgnPrdResOnSyncInfo**](#GetRmvNotAssgnPrdResOnSyncInfo)
   Retrieves environment informations for the RmvNotAssgnPrdResOnSync parameter.
 
    [**GetSaveControlFlowInPROModeInfo**](#GetSaveControlFlowInPROModeInfo)
   Retrieves environment informations for the SaveControlFlowInPROMode parameter.
 
    [**GetSavePPRNoDetailingInfo**](#GetSavePPRNoDetailingInfo)
   Retrieves environment informations for the SavePPRNoDetailing parameter.
 
    [**GetSaveRelationToUnExposedPartInfo**](#GetSaveRelationToUnExposedPartInfo)
   Retrieves environment informations for the SaveRelationToUnExposedPart parameter.
 
    [**GetSaveShowEffctvtPanelInfo**](#GetSaveShowEffctvtPanelInfo)
   Retrieves environment informations for the SaveShowEffctvtPanel parameter.
 
    [**GetSaveV5CalcTimeInfo**](#GetSaveV5CalcTimeInfo)
   Retrieves environment informations for the SaveV5CalcTime parameter.
 
    [**GetShowOnlyFilteredObjectsInfo**](#GetShowOnlyFilteredObjectsInfo)
   Retrieves environment informations for the ShowOnlyFilteredObjects parameter.
 
    [**SetAppendContextChkBLock**](#SetAppendContextChkBLock)
  Locks or unlocks the AppendContextChkB parameter.
 
    [**SetApplyLabelEffToAltChildLock**](#SetApplyLabelEffToAltChildLock)
  Locks or unlocks the ApplyLabelEffToAltChild parameter.
 
    [**SetAutoLoadMfgCtxLock**](#SetAutoLoadMfgCtxLock)
  Locks or unlocks the AutoLoadMfgCtx parameter.
 
    [**SetAutoLoadSrvMfgCtxLock**](#SetAutoLoadSrvMfgCtxLock)
  Locks or unlocks the AutoLoadSrvMfgCtx parameter.
 
    [**SetAutoLoadVolCtxLock**](#SetAutoLoadVolCtxLock)
  Locks or unlocks the AutoLoadVolCtx parameter.
 
    [**SetDisableShapeRollUpLock**](#SetDisableShapeRollUpLock)
  Locks or unlocks the DisableShapeRollUp parameter.
 
    [**SetIssueRepositoryPathLock**](#SetIssueRepositoryPathLock)
   Locks or unlocks the IssueRepositoryPath parameter.
 
    [**SetLinkSendModeLock**](#SetLinkSendModeLock)
   Locks or unlocks the LinkSendMode parameter.
 
    [**SetLoad3dStateAndPosLock**](#SetLoad3dStateAndPosLock)
  Locks or unlocks the Load3dStateAndPos parameter.
 
    [**SetLoadAllChildProcMfgCtxLock**](#SetLoadAllChildProcMfgCtxLock)
  Locks or unlocks the LoadAllChildProcMfgCtx parameter.
 
    [**SetLoadAssocPrdResChildLock**](#SetLoadAssocPrdResChildLock)
  Locks or unlocks the LoadAssocPrdResChild parameter.
 
    [**SetLoadChildProcMfgCtxLock**](#SetLoadChildProcMfgCtxLock)
  Locks or unlocks the LoadChildProcMfgCtx parameter.
 
    [**SetLoadCtxWithFileGeometryLock**](#SetLoadCtxWithFileGeometryLock)
  Locks or unlocks the LoadCtxWithFileGeometry parameter.
 
    [**SetLoadDispMfgCtxLock**](#SetLoadDispMfgCtxLock)
  Locks or unlocks the LoadDispMfgCtx parameter.
 
    [**SetLoadDuplicatesInContextTreeChkBLock**](#SetLoadDuplicatesInContextTreeChkBLock)
  Locks or unlocks the LoadDuplicatesChkB parameter.
 
    [**SetLoadENVGeomFromENVdbLock**](#SetLoadENVGeomFromENVdbLock)
  Locks or unlocks the LoadENVGeomFromENVdb parameter.
 
    [**SetLoadFeedProcMfgCtxLock**](#SetLoadFeedProcMfgCtxLock)
  Locks or unlocks the SaveV5CalcTime parameter.
 
    [**SetLoadMfgAssmblyLock**](#SetLoadMfgAssmblyLock)
  Locks or unlocks the LoadMfgAssmbly parameter.
 
    [**SetLoadMfgKitsLock**](#SetLoadMfgKitsLock)
  Locks or unlocks the LoadMfgKits parameter.
 
    [**SetLoadPSSDataLock**](#SetLoadPSSDataLock)
  Locks or unlocks the LoadPSSData parameter.
 
    [**SetLoadPrdResUserAttribsLock**](#SetLoadPrdResUserAttribsLock)
  Locks or unlocks the LoadPrdResUserAttribs parameter.
 
    [**SetLoadResGeoLock**](#SetLoadResGeoLock)
  Locks or unlocks the LoadResGeo parameter.
 
    [**SetLoadUnconstrainedMfgCtxLock**](#SetLoadUnconstrainedMfgCtxLock)
  Locks or unlocks the LoadUnconstrainedMfgCtx parameter.
 
    [**SetLockAssignedPrdOnLoadLock**](#SetLockAssignedPrdOnLoadLock)
  Locks or unlocks the LockAssignedPrdOnLoad parameter.
 
    [**SetMailClientLaunchModeLock**](#SetMailClientLaunchModeLock)
   Locks or unlocks the MailClientLaunchMode parameter.
 
    [**SetMfgCtxPrevProcRelationTypeLock**](#SetMfgCtxPrevProcRelationTypeLock)
  Locks or unlocks the GetMfgCtxPrevProcRelationType parameter.
 
    [**SetOnlyLoadCtxWithGeometryLock**](#SetOnlyLoadCtxWithGeometryLock)
  Locks or unlocks the OnlyLoadCtxWithGeometry parameter.
 
    [**SetOpenModeForLoadLock**](#SetOpenModeForLoadLock)
  Locks or unlocks the OpenModeForLoad parameter.
 
    [**SetPackAndGoRepositoryPathLock**](#SetPackAndGoRepositoryPathLock)
   Locks or unlocks the PackAndGoRepositoryPath parameter.
 
    [**SetPostLoadScriptOptionLock**](#SetPostLoadScriptOptionLock)
  Locks or unlocks the PostLoadScriptOption parameter.
 
    [**SetPostLoadScriptPathLock**](#SetPostLoadScriptPathLock)
   Locks or unlocks the PostLoadScriptPath parameter.
 
    [**SetPostLoadVBAModuleLock**](#SetPostLoadVBAModuleLock)
   Locks or unlocks the PostLoadVBAModule parameter.
 
    [**SetPrevProcParseTypeForMfgCtxLock**](#SetPrevProcParseTypeForMfgCtxLock)
  Locks or unlocks the PrevProcParseTypeForMfgCtx parameter.
 
    [**SetProcProdRelationsLock**](#SetProcProdRelationsLock)
  Locks or unlocks the ProcProdRelations parameter.
 
    [**SetProcResRelationsLock**](#SetProcResRelationsLock)
  Locks or unlocks the ProcResRelations parameter.
 
    [**SetRmvNotAssgnPrdResOnSyncLock**](#SetRmvNotAssgnPrdResOnSyncLock)
  Locks or unlocks the RmvNotAssgnPrdResOnSync parameter.
 
    [**SetSaveControlFlowInPROModeLock**](#SetSaveControlFlowInPROModeLock)
  Locks or unlocks the SaveControlFlowInPROMode parameter.
 
    [**SetSavePPRNoDetailingLock**](#SetSavePPRNoDetailingLock)
  Locks or unlocks the SavePPRNoDetailing parameter.
 
    [**SetSaveRelationToUnExposedPartLock**](#SetSaveRelationToUnExposedPartLock)
  Locks or unlocks the SaveRelationToUnExposedPart parameter.
 
    [**SetSaveShowEffctvtPanelLock**](#SetSaveShowEffctvtPanelLock)
  Locks or unlocks the SaveShowEffctvtPanel parameter.
 
    [**SetSaveV5CalcTimeLock**](#SetSaveV5CalcTimeLock)
  Locks or unlocks the SaveV5CalcTime parameter.
 
    [**SetShowOnlyFilteredObjectsLock**](#SetShowOnlyFilteredObjectsLock)
  Locks or unlocks the ShowOnlyFilteredObjects parameter.

 ## Properties   

   **Parameters:**

     oIssueRepositoryPath
    [out]   Path stored in settings (or default path if none stored)

   **Returns:** 
      `S_OK` if everything ran ok

   **Parameters:**

     ioLinkSendMode
    [inout]   The value stored in settings (or default value if none stored)
   **Legal values**:
     
0: If link location is to be sent 
     
1: If link itself is to be sent (as attachment)

   **Returns:** 
      `S_OK` if everything ran ok

   **Parameters:**

     ioMailClientLaunchMode
    [inout]   The value stored in settings (or default value if none stored)
   **Legal values**:
     
1: If mail client is to be launched
     
0: If mail client is not to be launched

   **Returns:** 
      `S_OK` if everything ran ok

   **Parameters:**

     oOpenModeForLoad[out]
       The mode with which the data will be loaded in hub.
    The possible values are as follows
       0: Read-Write Mode (Default)
       1: Partial Read Only Mode
       2: Read Only mode

   **Parameters:**

     ioPackAndGoRepositoryPath
    [out]   Path stored in settings (or default path if none stored)

   **Returns:** 
      `S_OK` if everything ran ok

   **Parameters:**

     oPostLoadScriptPath
    [out]   Path stored in settings (or default path if none stored)

   **Returns:** 
      `S_OK` if everything ran ok

   **Parameters:**

     ioPostLoadVBAModule
    [inout]   VBA Module name stored in settings 

   **Returns:** 
      `S_OK` if everything ran ok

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

     oInfo
                  	Address of an object CATSettingInfo.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oInfo
                  	Address of an object CATSettingInfo.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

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

     oInfo
                  	Address of an object CATSettingInfo.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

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

     oInfo
                  	Address of an object CATSettingInfo.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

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

     oInfo
                  	Address of an object CATSettingInfo.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oInfo
                  	Address of an object CATSettingInfo.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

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
	  
1 :   to lock the parameter.
 	  
0:   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0:   to unlock the parameter.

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
	  
1 :   to lock the parameter.
 	  
0:   to unlock the parameter.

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
	  
1 :   to lock the parameter.
 	  
0:   to unlock the parameter.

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

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0:   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0:   to unlock the parameter.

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
