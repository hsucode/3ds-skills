# GeneralSessionSettingAtt (Object)

*** Setting controller for the General property tab page.***  

 **Role**: This interface is implemented by a component which
 represents the controller of the general settings.---

 ## Property Index
 
    [**AutoSave**](#AutoSave)
  Returns the data save parameter.
 
    [**Conferencing**](#Conferencing)
  Returns the conference driver parameter.
 
    [**DragDrop**](#DragDrop)
  Returns the drag & drop parameter.
 
    [**RefDoc**](#RefDoc)
  Returns the referenced documents parameter.
 
    [**TimeRoll**](#TimeRoll)
  Returns the data save parameter (in milliseconds).
 
    [**UIStyle**](#UIStyle)
  Returns the user interface style parameter.

 ## Method Index
 
    [**GetAutoSaveInfo**](#GetAutoSaveInfo)
    Retrieves environment informations for the data save parameter.
 
    [**GetConferencingInfo**](#GetConferencingInfo)
    Retrieves environment informations for the conference driver parameter.
 
    [**GetDragDropInfo**](#GetDragDropInfo)
    Retrieves environment informations for the drag & drop parameter.
 
    [**GetRefDocInfo**](#GetRefDocInfo)
    Retrieves environment informations for the referenced documents parameter.
 
    [**GetUIStyleInfo**](#GetUIStyleInfo)
    Retrieves environment informations for the user interface style parameter.
 
    [**SetAutoSaveLock**](#SetAutoSaveLock)
  Locks or unlocks the data save parameter.
 
    [**SetConferencingLock**](#SetConferencingLock)
  Locks or unlocks the conference driver parameter.
 
    [**SetDragDropLock**](#SetDragDropLock)
  Locks or unlocks the drag & drop parameter.
 
    [**SetRefDocLock**](#SetRefDocLock)
  Locks or unlocks the referenced documents parameter.
 
    [**SetUIStyleLock**](#SetUIStyleLock)
  Locks or unlocks the user interface style parameter.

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
