# GlobalStatisticsSettingAtt (Object)

 Interface for Global statistic Controler
 **Role**: the global statistics controler manages the values of all or
 only a part of the attributes available for all the statistics thematics.  

---

 ## Property Index
 
    [**BufferSize**](#BufferSize)
  Returns or sets the size of buffer.
 
    [**CopyDirectory**](#CopyDirectory)
  Returns or sets the path of the copy directory.
 
    [**MaxCopyFile**](#MaxCopyFile)
  Returns or sets the maximum number of copy files.
 
    [**MaxSizePerFile**](#MaxSizePerFile)
  Returns or sets the maximum size per file.

 ## Method Index
 
    [**GetThematicsParameterInfo**](#GetThematicsParameterInfo)
   Retrieves environment informations for the global statistics parameters.
 
    [**SetThematicsParameterLock**](#SetThematicsParameterLock)
  Locks or unlocks the global statistics parameters.

 ## Properties   

   **Returns:** 
   	**Legal values**:
	  
S_OK  :  on Success
 	  
E_FAIL:  on Failure

   **Returns:** 
   	**Legal values**:
	  
S_OK  :  on Success
 	  
E_FAIL:  on Failure

   **Returns:** 
   	**Legal values**:
	  
S_OK  :  on Success
 	  
E_FAIL:  on Failure

   **Returns:** 
   	**Legal values**:
	  
S_OK  :  on Success
 	  
E_FAIL:  on Failure

 ## Methods   

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK  :  on Success
 	  
E_FAIL:  on Failure

---
