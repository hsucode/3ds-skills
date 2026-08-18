# AnalysisPostProANRSettingAtt (Object)

***   Interface to handle the Analysis & Simulation "PostProcessingSetting".***  

---

 ## Property Index
 
    [**DMUPlayerDeformation**](#DMUPlayerDeformation)
  Returns or sets the DMUPlayerDeformation parameter.
 
    [**DMUPlayerMode**](#DMUPlayerMode)
  Returns or sets the DMUPlayerMode parameter.
 
    [**DMUPlayerStepsNumber**](#DMUPlayerStepsNumber)
  Returns or sets the DMUPlayerStepsNumber parameter.

 ## Method Index
 
    [**GetDMUPlayerDeformationInfo**](#GetDMUPlayerDeformationInfo)
   Retrieves environment informations for the DMUPlayerDeformation parameter.
 
    [**GetDMUPlayerModeInfo**](#GetDMUPlayerModeInfo)
   Retrieves environment informations for the DMUPlayerMode parameter.
 
    [**SetDMUPlayerDeformationLock**](#SetDMUPlayerDeformationLock)
  Locks or unlocks the DMUPlayerDeformation parameter.
 
    [**SetDMUPlayerModeLock**](#SetDMUPlayerModeLock)
  Locks or unlocks the DMUPlayerMode parameter.

 ## Properties   

   **Parameters:**

     iDMUPlayerDeformation
    **Legal values**:
   
1 : Deformation is real
   
2 : Deformation is amplified
 Ensure consistency with the C++ interface to which the work is delegated.

   **Parameters:**

     iDMUPlayerMode
    **Legal values**:
   
1 : Mode is One Occurrence
   
2 : Mode is All Occurrences
 Ensure consistency with the C++ interface to which the work is delegated.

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
