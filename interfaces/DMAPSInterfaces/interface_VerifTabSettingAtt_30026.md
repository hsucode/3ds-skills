# VerifTabSettingAtt (Object)

*** ***  

---

 ## Property Index
 
    [**AllResourceFilter**](#AllResourceFilter)
  Returns or sets the value to signify Whether all the  resources will appear during
 Process Navigation
 **Role**: Returns or sets the value to signify Whether all the  resources will appear during
 Process Navigation
 
    [**AutoReframeFilter**](#AutoReframeFilter)
  Returns or sets the value to signify Whether the 'Auto Reframe' will happen during
 Process navigation
 **Role**: Returns or sets the value to signify Whether all the items/resources 
 will be  reframed during Process Navigation
 
    [**ImpliedResourceFilter**](#ImpliedResourceFilter)
  Returns or sets the value to signify Whether the Assigned resource will appear during
 Process Navigation
 **Role**: Returns or sets the value to signify Whether all the Assigned resource will appear during
 Process Navigation

 ## Method Index
 
    [**GetAllResourceFilterInfo**](#GetAllResourceFilterInfo)
   Retrieves environment informations for the "View All Resources" parameter.
 
    [**GetAutoReframeFilterInfo**](#GetAutoReframeFilterInfo)
   Retrieves environment informations for the "Auto Reframe" parameter.
 
    [**GetImpliedResourceFilterInfo**](#GetImpliedResourceFilterInfo)
   Retrieves environment informations for the "View Implied Resource" parameter.
 
    [**SetAllResourceFilterLock**](#SetAllResourceFilterLock)
  Locks or unlocks the "View All Resources" parameter.
 
    [**SetAutoReframeFilterLock**](#SetAutoReframeFilterLock)
  Locks or unlocks the "Auto Reframe" parameter.
 
    [**SetImpliedResourceFilterLock**](#SetImpliedResourceFilterLock)
  Locks or unlocks the Xxx parameter.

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
