# MaterialESSObjectSettingAtt (Object)

***   The interface to access a CATIAMaterialESSObjectSettingAtt.***  

---

 ## Property Index
 
    [**MemberMaterial**](#MemberMaterial)
  Returns or sets the MemberMaterial parameter.
 
    [**PlateMaterial**](#PlateMaterial)
  Returns or sets the PlateMaterial parameter.

 ## Method Index
 
    [**GetMemberMaterialInfo**](#GetMemberMaterialInfo)
   Retrieves environment informations for the MemberMaterial parameter.
 
    [**GetPlateMaterialInfo**](#GetPlateMaterialInfo)
   Retrieves environment informations for the PlateMaterial parameter.
 
    [**SetMemberMaterialLock**](#SetMemberMaterialLock)
  Locks or unlocks the MemberMaterial parameter.
 
    [**SetPlateMaterialLock**](#SetPlateMaterialLock)
  Locks or unlocks the PlateMaterial parameter.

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
