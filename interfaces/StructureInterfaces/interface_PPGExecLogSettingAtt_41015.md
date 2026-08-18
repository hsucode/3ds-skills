# PPGExecLogSettingAtt (Object)

***   The interface to access a CATIAPPGExecLogSettingAtt.***  

---

 ## Property Index
 
    [**ExecLogPath**](#ExecLogPath)
  Returns or sets the Xxx parameter.
 
    [**GenExecLog**](#GenExecLog)

 ## Method Index
 
    [**GetExecLogPathInfo**](#GetExecLogPathInfo)
   Retrieves environment informations for the Xxx parameter.
 
    [**GetGenExecLogInfo**](#GetGenExecLogInfo)
  
    [**SetExecLogPathLock**](#SetExecLogPathLock)
  Locks or unlocks the Xxx parameter.
 
    [**SetGenExecLogLock**](#SetGenExecLogLock)
 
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

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.
