# DocumentationSettingAtt (Object)

*** Setting controller for the Help property tab page.***  

 **Role**: This interface is implemented by a component which
 represents the controller of the documentation settings.---

 ## Property Index
 
    [**CompanionPath**](#CompanionPath)
  Returns the User Companion location (path) parameter.
 
    [**DocLanguage**](#DocLanguage)
  Returns the technical documentation language parameter.
 
    [**Priority**](#Priority)
  Returns the contextual priority parameter.
 
    [**TechnicalDocumentationPath**](#TechnicalDocumentationPath)
  Returns the technical documentation location (path) parameter.

 ## Method Index
 
    [**GetCompanionPathInfo**](#GetCompanionPathInfo)
    Retrieves environment informations for the User Companion location parameter.
 
    [**GetDocLanguageInfo**](#GetDocLanguageInfo)
    Retrieves environment informations for the technical documentation language parameter.
 
    [**GetPriorityInfo**](#GetPriorityInfo)
    Retrieves environment informations for the contextual priority parameter.
 
    [**GetTechnicalDocumentationPathInfo**](#GetTechnicalDocumentationPathInfo)
    Retrieves environment informations for the technical documentation location parameter.
 
    [**SetCompanionPathLock**](#SetCompanionPathLock)
  Locks or unlocks the User Companion location parameter.
 
    [**SetDocLanguageLock**](#SetDocLanguageLock)
  Locks or unlocks the technical documentation language parameter.
 
    [**SetPriorityLock**](#SetPriorityLock)
  Locks or unlocks the contextual priority parameter.
 
    [**SetTechnicalDocumentationPathLock**](#SetTechnicalDocumentationPathLock)
  Locks or unlocks the technical documentation location parameter.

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
