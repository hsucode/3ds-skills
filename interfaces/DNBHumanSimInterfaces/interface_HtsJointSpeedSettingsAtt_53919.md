# HtsJointSpeedSettingsAtt (Object)

*** Interface representing xxx.***  

 **Role**: Components that implement
 DNBIAHtsJointSpeedSettingAtt are ...
 
 Do not use the DNBIAHtsJointSpeedSettingAtt interface for such and such

 ClassReference, Class#MethodReference, #InternalMethod...
---

 ## Property Index
 
    [**AllJointsSpeed**](#AllJointsSpeed)
  Returns or sets the JointSpeed parameter.
 
    [**Rating**](#Rating)
  Returns or sets the Rating parameter.

 ## Method Index
 
    [**GetAllJointsSpeedInfo**](#GetAllJointsSpeedInfo)
   Retrieves environment informations for the JointSpeed parameter.
 
    [**GetRatingInfo**](#GetRatingInfo)
   Retrieves environment informations for the Rating parameter.
 
    [**SetAllJointsSpeedLock**](#SetAllJointsSpeedLock)
  Locks or unlocks the JointSpeed parameter.
 
    [**SetRatingLock**](#SetRatingLock)
  Locks or unlocks the Rating parameter.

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
