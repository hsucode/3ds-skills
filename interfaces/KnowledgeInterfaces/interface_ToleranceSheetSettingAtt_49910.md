# ToleranceSheetSettingAtt (Object)

***   The interface to access a CATIAToleranceSheetSettingAtt.***  

 This interface may be used to read or modify in the CATIA\Tools\Option the settings values
 of Tolerance sheet.---

 ## Property Index
 
    [**AngleMaxTolerance**](#AngleMaxTolerance)
  Returns or sets the AngleMaxTolerance parameter.
 
    [**AngleMinTolerance**](#AngleMinTolerance)
  Returns or sets the AngleMinTolerance parameter.
 
    [**DefaultTolerance**](#DefaultTolerance)
  Returns or sets the DefaultTolerance parameter.
 
    [**LengthMaxTolerance**](#LengthMaxTolerance)
  Returns or sets the LengthMaxTolerance parameter.
 
    [**LengthMinTolerance**](#LengthMinTolerance)
  Returns or sets the LengthMinTolerance parameter.

 ## Method Index
 
    [**GetAngleMaxToleranceInfo**](#GetAngleMaxToleranceInfo)
   Retrieves environment informations for the AngleMaxTolerance parameter.
 
    [**GetAngleMinToleranceInfo**](#GetAngleMinToleranceInfo)
   Retrieves environment informations for the AngleMinTolerance parameter.
 
    [**GetDefaultToleranceInfo**](#GetDefaultToleranceInfo)
   Retrieves environment informations for the DefaultTolerance parameter.
 
    [**GetLengthMaxToleranceInfo**](#GetLengthMaxToleranceInfo)
   Retrieves environment informations for the LengthMaxTolerance parameter.
 
    [**GetLengthMinToleranceInfo**](#GetLengthMinToleranceInfo)
   Retrieves environment informations for the LengthMinTolerance parameter.
 
    [**SetAngleMaxToleranceLock**](#SetAngleMaxToleranceLock)
  Locks or unlocks the AngleMaxTolerance parameter.
 
    [**SetAngleMinToleranceLock**](#SetAngleMinToleranceLock)
  Locks or unlocks the AngleMinTolerance parameter.
 
    [**SetDefaultToleranceLock**](#SetDefaultToleranceLock)
  Locks or unlocks the DefaultTolerance parameter.
 
    [**SetLengthMaxToleranceLock**](#SetLengthMaxToleranceLock)
  Locks or unlocks the LengthMaxTolerance parameter.
 
    [**SetLengthMinToleranceLock**](#SetLengthMinToleranceLock)
  Locks or unlocks the LengthMinTolerance parameter.

 ## Properties   

   **Parameters:**

     oAngleMaxTolerance
       The angle maximum tolerance value.

   **Parameters:**

     oAngleMinTolerance
       The angle minimum tolerance value.

   **Parameters:**

     oDefaultTolerance
   	**Legal values**:
	  
0 :   to not accept a default tolerance
 	  
1 :   to accept a default tolerance.

   **Parameters:**

     oLengthMaxTolerance
       The length maximum tolerance value.

   **Parameters:**

     oLengthMinTolerance
       The length minimum tolerance value.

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
