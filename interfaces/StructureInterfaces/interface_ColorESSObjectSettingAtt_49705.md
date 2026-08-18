# ColorESSObjectSettingAtt (Object)

***   The interface to access a CATIAColorESSObjectSettingAtt.***  

---

 ## Method Index
 
    [**GetMemberColor**](#GetMemberColor)
  Returns or sets the MemberColor parameter.
 
    [**GetMemberColorInfo**](#GetMemberColorInfo)
   Retrieves environment informations for the MemberColor parameter.
 
    [**GetPlateColor**](#GetPlateColor)
  Returns or sets the PlateColor parameter.
 
    [**GetPlateColorInfo**](#GetPlateColorInfo)
   Retrieves environment informations for the PlateColor parameter.
 
    [**SetMemberColor**](#SetMemberColor)
  
    [**SetMemberColorLock**](#SetMemberColorLock)
  Locks or unlocks the MemberColor parameter.
 
    [**SetPlateColor**](#SetPlateColor)
  
    [**SetPlateColorLock**](#SetPlateColorLock)
  Locks or unlocks the PlateColor parameter.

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
