# TypeESSObjectSettingAtt (Object)

***   The interface to access a CATIATypeESSObjectSettingAtt.***  

---

 ## Property Index
 
    [**MemberTypes**](#MemberTypes)
  Returns or sets the MemberTypes parameter.
 
    [**PlateTypes**](#PlateTypes)
  Returns or sets the PlateTypes parameter.

 ## Method Index
 
    [**GetMemberTypesInfo**](#GetMemberTypesInfo)
   Retrieves environment informations for the MemberTypes parameter.
 
    [**GetPlateTypesInfo**](#GetPlateTypesInfo)
   Retrieves environment informations for the PlateTypes parameter.
 
    [**SetMemberTypesLock**](#SetMemberTypesLock)
  Locks or unlocks the MemberTypes parameter.
 
    [**SetPlateTypesLock**](#SetPlateTypesLock)
  Locks or unlocks the PlateTypes parameter.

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
