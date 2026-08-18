# ImportD5SettingAtt (Object)

***   Interface to handle parameters of General-Compatibility-DELMIA D5 Tools Options Tab page.***  

 **Role**: This interface is implemented by a component which 
 represents the controller of DELMIA D5 Tools Options parameter settings.
 
 - Methods to set value of each parameter xxx
 - Methods to get value of each parameter xxx
 - Methods to get information on each parameter xxx
 - Methods to lock/unlock value of each parameter xxx
 
 Here are the list of parameters to use and their meanings:
 
 **ImportLibrary**: define the D5 root libraries. For several 
libraries, they are separated by the character **;**.
  
  D:\Syslib;D:\Robotlib;                 for Windows
  /usr/deneb/Syslib;/usr/deneb/Robotlib; for UNIX

 - **ImportConfigFile**: defines the configuration file to append.
 - **ImportConfigFile**: defines the configuration file to append.
 **ImportPDBCache**  : defines the D5 pdb cache directory for UG 
files.
 **ImportRecording** : defines the option for importing D5 recording 
file into V5 replays.
 **ImportUserViews** : defines the option for importing D5 user views 
 into V5 cameras. For workcells only.
 **ImportAnnotation**: defines the option for importing D5 annotations
 into V5 3D annotations. For workcells only.
 **ImportWclMessage**: defines the option for displaying the D5 
workcell messages after importing. Message is stored on the product. For 
workcells only.
 **ImportCollision** : defines the option for importing D5 collision 
queues into V5 interferences objects. For workcells only.
 **ImportFloor**     : defines the option for importing D5 floor into 
V5 Area. For workcells only.
 **ImportUserAttr**  : defines the option for importing D5 user 
attributes into V5 knowledgeware parameters.
 **ImportEdge**      : defines the option for importing D5 geometric 
(edge) information.
 **ImportCoorsys**   : defines the option for importing D5 coorsys 
into V5 frames of interests (by default as DESIGN).
 **ImportToolFrm**   : defines the option for importing D5 tool frame 
into V5 frames of interests (by default as TOOL).
 **ImportBaseFrm**   : defines the option for importing D5 base frame 
into V5 base frames of interests (by default as BASE).
 **ImportWclPath**   : defines the option for importing D5 workcell 
paths into V5 frames of interests (by default as MANUFACTURING).
 **VisCoorsys**      : defines the visibility status at the import of
D5 coorsys.
 **VisToolFrm**      : defines the visibility status at the import of
D5 tool frame.
 **VisBaseFrm**      : defines the visibility status at the import of
D5 base frame.
 **VisWclPath**      : defines the visibility status at the import of
D5 workcell paths.
 **TypeCoorsys**     : defines the V5 frame of interest matching type
when importing D5 coorsys.
 **TypeToolFrm**     : defines the V5 frame of interest matching type
when importing D5 tool frame.
 **TypeBaseFrm**     : defines the V5 frame of interest matching type
when importing D5 base frame.
 **TypeWclPath**     : defines the V5 frame of interest matching type
when importing D5 workcell paths.
 ---

 ## Property Index
 
    [**ImportAnnotation**](#ImportAnnotation)
  Returns or sets the ImportAnnotation parameter.
 
    [**ImportBaseFrm**](#ImportBaseFrm)
  Returns or sets the ImportBaseFrm parameter.
 
    [**ImportCollision**](#ImportCollision)
  Returns or sets the ImportCollision parameter.
 
    [**ImportConfigFile**](#ImportConfigFile)
  Returns or sets the ImportConfigFile parameter.
 
    [**ImportCoorsys**](#ImportCoorsys)
  Returns or sets the ImportCoorsys parameter.
 
    [**ImportEdge**](#ImportEdge)
  Returns or sets the ImportEdge parameter.
 
    [**ImportFloor**](#ImportFloor)
  Returns or sets the ImportFloor parameter.
 
    [**ImportLibrary**](#ImportLibrary)
  Returns or sets the ImportLibrary parameter.
 
    [**ImportPDBCache**](#ImportPDBCache)
  Returns or sets the ImportPDBCache parameter.
 
    [**ImportRecording**](#ImportRecording)
  Returns or sets the ImportRecording parameter.
 
    [**ImportToolFrm**](#ImportToolFrm)
  Returns or sets the ImportToolFrm parameter.
 
    [**ImportUserAttr**](#ImportUserAttr)
  Returns or sets the ImportUserAttr parameter.
 
    [**ImportUserViews**](#ImportUserViews)
  Returns or sets the ImportUserViews parameter.
 
    [**ImportWclMessage**](#ImportWclMessage)
  Returns or sets the ImportWclMessage parameter.
 
    [**ImportWclPath**](#ImportWclPath)
  Returns or sets the ImportWclPath parameter.
 
    [**TypeBaseFrm**](#TypeBaseFrm)
  Returns or sets the TypeBaseFrm parameter.
 
    [**TypeCoorsys**](#TypeCoorsys)
  Returns or sets the TypeCoorsys parameter.
 
    [**TypeToolFrm**](#TypeToolFrm)
  Returns or sets the TypeToolFrm parameter.
 
    [**TypeWclPath**](#TypeWclPath)
  Returns or sets the TypeWclPath parameter.
 
    [**VisBaseFrm**](#VisBaseFrm)
  Returns or sets the VisBaseFrm parameter.
 
    [**VisCoorsys**](#VisCoorsys)
  Returns or sets the VisCoorsys parameter.
 
    [**VisToolFrm**](#VisToolFrm)
  Returns or sets the VisToolFrm parameter.
 
    [**VisWclPath**](#VisWclPath)
  Returns or sets the VisWclPath parameter.

 ## Method Index
 
    [**GetImportAnnotationInfo**](#GetImportAnnotationInfo)
   Retrieves environment informations for the ImportAnnotation parameter.
 
    [**GetImportBaseFrmInfo**](#GetImportBaseFrmInfo)
   Retrieves environment informations for the ImportBaseFrm parameter.
 
    [**GetImportCollisionInfo**](#GetImportCollisionInfo)
   Retrieves environment informations for the ImportCollision parameter.
 
    [**GetImportConfigFileExpanded**](#GetImportConfigFileExpanded)
  Returns the ImportConfigFile parameter (manages expanded file pathnames).
 
    [**GetImportConfigFileInfo**](#GetImportConfigFileInfo)
   Retrieves environment informations for the ImportConfigFile parameter.
 
    [**GetImportCoorsysInfo**](#GetImportCoorsysInfo)
   Retrieves environment informations for the ImportCoorsys parameter.
 
    [**GetImportEdgeInfo**](#GetImportEdgeInfo)
   Retrieves environment informations for the ImportEdge parameter.
 
    [**GetImportFloorInfo**](#GetImportFloorInfo)
   Retrieves environment informations for the ImportFloor parameter.
 
    [**GetImportLibraryExpanded**](#GetImportLibraryExpanded)
  Returns the ImportLibrary parameter (manages expanded file pathnames).
 
    [**GetImportLibraryInfo**](#GetImportLibraryInfo)
   Retrieves environment informations for the ImportLibrary parameter.
 
    [**GetImportPDBCacheExpanded**](#GetImportPDBCacheExpanded)
  Returns the ImportPDBCache parameter (manages expanded file pathnames).
 
    [**GetImportPDBCacheInfo**](#GetImportPDBCacheInfo)
   Retrieves environment informations for the ImportPDBCache parameter.
 
    [**GetImportRecordingInfo**](#GetImportRecordingInfo)
   Retrieves environment informations for the ImportRecording parameter.
 
    [**GetImportToolFrmInfo**](#GetImportToolFrmInfo)
   Retrieves environment informations for the ImportToolFrm parameter.
 
    [**GetImportUserAttrInfo**](#GetImportUserAttrInfo)
   Retrieves environment informations for the ImportUserAttr parameter.
 
    [**GetImportUserViewsInfo**](#GetImportUserViewsInfo)
   Retrieves environment informations for the ImportUserViews parameter.
 
    [**GetImportWclMessageInfo**](#GetImportWclMessageInfo)
   Retrieves environment informations for the ImportWclMessage parameter.
 
    [**GetImportWclPathInfo**](#GetImportWclPathInfo)
   Retrieves environment informations for the ImportWclPath parameter.
 
    [**GetTypeBaseFrmInfo**](#GetTypeBaseFrmInfo)
   Retrieves environment informations for the TypeBaseFrm parameter.
 
    [**GetTypeCoorsysInfo**](#GetTypeCoorsysInfo)
   Retrieves environment informations for the TypeCoorsys parameter.
 
    [**GetTypeToolFrmInfo**](#GetTypeToolFrmInfo)
   Retrieves environment informations for the TypeToolFrm parameter.
 
    [**GetTypeWclPathInfo**](#GetTypeWclPathInfo)
   Retrieves environment informations for the TypeWclPath parameter.
 
    [**GetVisBaseFrmInfo**](#GetVisBaseFrmInfo)
   Retrieves environment informations for the VisBaseFrm parameter.
 
    [**GetVisCoorsysInfo**](#GetVisCoorsysInfo)
   Retrieves environment informations for the VisCoorsys parameter.
 
    [**GetVisToolFrmInfo**](#GetVisToolFrmInfo)
   Retrieves environment informations for the VisToolFrm parameter.
 
    [**GetVisWclPathInfo**](#GetVisWclPathInfo)
   Retrieves environment informations for the VisWclPath parameter.
 
    [**SetImportAnnotationLock**](#SetImportAnnotationLock)
  Locks or unlocks the ImportAnnotation parameter.
 
    [**SetImportBaseFrmLock**](#SetImportBaseFrmLock)
  Locks or unlocks the ImportBaseFrm parameter.
 
    [**SetImportCollisionLock**](#SetImportCollisionLock)
  Locks or unlocks the ImportCollision parameter.
 
    [**SetImportConfigFileLock**](#SetImportConfigFileLock)
  Locks or unlocks the ImportConfigFile parameter.
 
    [**SetImportCoorsysLock**](#SetImportCoorsysLock)
  Locks or unlocks the ImportCoorsys parameter.
 
    [**SetImportEdgeLock**](#SetImportEdgeLock)
  Locks or unlocks the ImportEdge parameter.
 
    [**SetImportFloorLock**](#SetImportFloorLock)
  Locks or unlocks the ImportFloor parameter.
 
    [**SetImportLibraryLock**](#SetImportLibraryLock)
  Locks or unlocks the ImportLibrary parameter.
 
    [**SetImportPDBCacheLock**](#SetImportPDBCacheLock)
  Locks or unlocks the ImportPDBCache parameter.
 
    [**SetImportRecordingLock**](#SetImportRecordingLock)
  Locks or unlocks the ImportRecording parameter.
 
    [**SetImportToolFrmLock**](#SetImportToolFrmLock)
  Locks or unlocks the ImportToolFrm parameter.
 
    [**SetImportUserAttrLock**](#SetImportUserAttrLock)
  Locks or unlocks the ImportUserAttr parameter.
 
    [**SetImportUserViewsLock**](#SetImportUserViewsLock)
  Locks or unlocks the ImportUserViews parameter.
 
    [**SetImportWclMessageLock**](#SetImportWclMessageLock)
  Locks or unlocks the ImportWclMessage parameter.
 
    [**SetImportWclPathLock**](#SetImportWclPathLock)
  Locks or unlocks the ImportWclPath parameter.
 
    [**SetTypeBaseFrmLock**](#SetTypeBaseFrmLock)
  Locks or unlocks the TypeBaseFrm parameter.
 
    [**SetTypeCoorsysLock**](#SetTypeCoorsysLock)
  Locks or unlocks the TypeCoorsys parameter.
 
    [**SetTypeToolFrmLock**](#SetTypeToolFrmLock)
  Locks or unlocks the TypeToolFrm parameter.
 
    [**SetTypeWclPathLock**](#SetTypeWclPathLock)
  Locks or unlocks the TypeWclPath parameter.
 
    [**SetVisBaseFrmLock**](#SetVisBaseFrmLock)
  Locks or unlocks the VisBaseFrm parameter.
 
    [**SetVisCoorsysLock**](#SetVisCoorsysLock)
  Locks or unlocks the VisCoorsys parameter.
 
    [**SetVisToolFrmLock**](#SetVisToolFrmLock)
  Locks or unlocks the VisToolFrm parameter.
 
    [**SetVisWclPathLock**](#SetVisWclPathLock)
  Locks or unlocks the VisWclPath parameter.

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
