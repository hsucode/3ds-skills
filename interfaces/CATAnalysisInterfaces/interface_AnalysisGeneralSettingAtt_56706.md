# AnalysisGeneralSettingAtt (Object)

*** Interface to handle the Analysis & Simulation "GeneralSetting".***  

---

 ## Property Index
 
    [**AnalysisCacheMode**](#AnalysisCacheMode)
  Tells if Product Structure Cache Mode will be handled.
 
    [**AnalysisLoadMode**](#AnalysisLoadMode)
  Retrieves if pointed document will be loaded.
 
    [**AnalysisNamingAuto**](#AnalysisNamingAuto)
  Tells if Automatic naming will be activated.
 
    [**DefaultAnalysisFlag**](#DefaultAnalysisFlag)
  Retrieves if a default analysis Case will be created.
 
    [**DefaultAnalysisTemplate**](#DefaultAnalysisTemplate)
  Retrieves the name of the default analysis Case that will be created.
 
    [**ViewAnalysisParameter**](#ViewAnalysisParameter)
  Retrieves if the Parameter set is visible in the feature tree of the analysis document.
 
    [**ViewAnalysisRelation**](#ViewAnalysisRelation)
  Retrieves if the Relation set is visible in the feature tree of the analysis document.

 ## Method Index
 
    [**GetAnalysisCacheModeInfo**](#GetAnalysisCacheModeInfo)
   Retrieves environment informations for the parameter.
 
    [**GetAnalysisLoadModeInfo**](#GetAnalysisLoadModeInfo)
   Retrieves environment informations for the parameter.
 
    [**GetAnalysisNamingAutoInfo**](#GetAnalysisNamingAutoInfo)
   Retrieves environment informations for the parameter.
 
    [**GetDefaultAnalysisFlagInfo**](#GetDefaultAnalysisFlagInfo)
   Retrieves environment informations for the default flag.
 
    [**GetDefaultAnalysisTemplateInfo**](#GetDefaultAnalysisTemplateInfo)
   Retrieves environment informations for the default template.
 
    [**GetViewAnalysisParameterInfo**](#GetViewAnalysisParameterInfo)
   Retrieves environment informations for the parameter.
 
    [**GetViewAnalysisRelationInfo**](#GetViewAnalysisRelationInfo)
   Retrieves environment informations for the parameter.
 
    [**SetAnalysisCacheModeLock**](#SetAnalysisCacheModeLock)
   Locks or unlocks the flag.
 
    [**SetAnalysisLoadModeLock**](#SetAnalysisLoadModeLock)
   Locks or unlocks the flag.
 
    [**SetAnalysisNamingAutoLock**](#SetAnalysisNamingAutoLock)
   Locks or unlocks the flag.
 
    [**SetDefaultAnalysisFlagLock**](#SetDefaultAnalysisFlagLock)
   Locks or unlocks the flag.
 
    [**SetDefaultAnalysisTemplateLock**](#SetDefaultAnalysisTemplateLock)
   Locks or unlocks the flag.
 
    [**SetViewAnalysisParameterLock**](#SetViewAnalysisParameterLock)
   Locks or unlocks the flag.
 
    [**SetViewAnalysisRelationLock**](#SetViewAnalysisRelationLock)
   Locks or unlocks the flag.

 ## Properties   

 ## Methods   

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

---
