# FunctionalSystemSettingAtt (Object)

*** Enables attribute access to PFD options.***  

---

 ## Property Index
 
    [**DocumentContentAtCreation**](#DocumentContentAtCreation)
  Returns or sets the DocumentContentAtCreation parameter.
 
    [**FunctionalActionPresentation**](#FunctionalActionPresentation)
  Returns or sets the FunctionalActionPresentation parameter.
 
    [**ShowParameters**](#ShowParameters)
  Returns or sets the ShowParameters parameter.
 
    [**ShowRelations**](#ShowRelations)
  Returns or sets the ShowRelations parameter.
 
    [**ShowSynchroStatusOfLocalParamCache**](#ShowSynchroStatusOfLocalParamCache)
  Returns or sets the ShowSynchroStatusOfLocalParamCache parameter.
 
    [**SplitFunctionalObjectName**](#SplitFunctionalObjectName)
  Returns or sets the SplitFunctionalObjectName parameter.
 
    [**StringUsedAsCarriageReturn**](#StringUsedAsCarriageReturn)
  Returns or sets the StringUsedAsCarriageReturn parameter.
 
    [**TypeOfIconOnFunctionalElement**](#TypeOfIconOnFunctionalElement)
  Returns or sets the TypeOfIconOnFunctionalElement parameter.

 ## Method Index
 
    [**GetDocumentContentAtCreationInfo**](#GetDocumentContentAtCreationInfo)
   Retrieves environment informations for the DocumentContentAtCreation parameter.
 
    [**GetFunctionalActionPresentationInfo**](#GetFunctionalActionPresentationInfo)
   Retrieves environment informations for the FunctionalActionPresentation parameter.
 
    [**GetShowParametersInfo**](#GetShowParametersInfo)
   Retrieves environment informations for the ShowParameters parameter.
 
    [**GetShowRelationsInfo**](#GetShowRelationsInfo)
   Retrieves environment informations for the ShowRelations parameter.
 
    [**GetShowSynchroStatusOfLocalParamCacheInfo**](#GetShowSynchroStatusOfLocalParamCacheInfo)
   Retrieves environment informations for the ShowSynchroStatusOfLocalParamCache parameter.
 
    [**GetSplitFunctionalObjectNameInfo**](#GetSplitFunctionalObjectNameInfo)
   Retrieves environment informations for the SplitFunctionalObjectName parameter.
 
    [**GetStringUsedAsCarriageReturnInfo**](#GetStringUsedAsCarriageReturnInfo)
   Retrieves environment informations for the StringUsedAsCarriageReturn parameter.
 
    [**GetTypeOfIconOnFunctionalElementInfo**](#GetTypeOfIconOnFunctionalElementInfo)
   Retrieves environment informations for the TypeOfIconOnFunctionalElement parameter.
 
    [**SetDocumentContentAtCreationLock**](#SetDocumentContentAtCreationLock)
  Locks or unlocks the DocumentContentAtCreation parameter.
 
    [**SetFunctionalActionPresentationLock**](#SetFunctionalActionPresentationLock)
  Locks or unlocks the FunctionalActionPresentation parameter.
 
    [**SetShowParametersLock**](#SetShowParametersLock)
  Locks or unlocks the ShowParameters parameter.
 
    [**SetShowRelationsLock**](#SetShowRelationsLock)
  Locks or unlocks the ShowRelations parameter.
 
    [**SetShowSynchroStatusOfLocalParamCacheLock**](#SetShowSynchroStatusOfLocalParamCacheLock)
  Locks or unlocks the ShowSynchroStatusOfLocalParamCache parameter.
 
    [**SetSplitFunctionalObjectNameLock**](#SetSplitFunctionalObjectNameLock)
  Locks or unlocks the SplitFunctionalObjectName parameter.
 
    [**SetStringUsedAsCarriageReturnLock**](#SetStringUsedAsCarriageReturnLock)
  Locks or unlocks the StringUsedAsCarriageReturn parameter.
 
    [**SetTypeOfIconOnFunctionalElementLock**](#SetTypeOfIconOnFunctionalElementLock)
  Locks or unlocks the TypeOfIconOnFunctionalElement parameter.

 ## Properties   

   **Parameters:**

     iDocumentContentAtCreation
    oDocumentContentAtCreation	Document Content At Creation Attribute
	**Legal values**:
	  
0 :  Sample elements
 	  
1:   empty

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDocumentContentAtCreation
    or oDocumentContentAtCreation	Functional Action Presentation
	**Legal values**:
	  
0 :  A   : Action
 	  
1:   SAO : Subject Action  Object
 	  
2:   ASO : Action  Subject Object

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iShowParameters
    or oShowParameters	Show Parameters
	**Legal values**:
	  
False :
 	  
True: 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iShowRelations
    or oShowRelations	Show Relations
	**Legal values**:
	  
False :
 	  
True:

   **Parameters:**

     iShowSynchroStatusOfLocalParamCache
    or oShowSynchroStatusOfLocalParamCache	Show Synchronisation Status OfLocal Parameter Cache
	**Legal values**:
	  
False : 
 	  
True  :

   **Parameters:**

     iSplitFunctionalObjectName
    or oSplitFunctionalObjectName	**Legal values**:
	  
False :  don't split functional object name
 	  
True  :  split Functional object name

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iStringUsedAsCarriageReturn
    or oStringUsedAsCarriageReturn	String Used As Carriage Return

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iTypeOfIconOnFunctionalElement
    or oTypeOfIconOnFunctionalElement	Type Of Icon On Functional Elements
	**Legal values**:
	  
0 :  indicate a current association with PPR links.
 	  
1:   indicate a current generative script.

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
