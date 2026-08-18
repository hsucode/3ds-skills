# BehaviorSettingAtt (Object)

*** Enables attribute access to BKT options.***  

---

 ## Property Index
 
    [**BKTAccessRights**](#BKTAccessRights)
  Returns or sets the BKTAccessRights parameter.
 
    [**BKTBehaviorOperationMessage**](#BKTBehaviorOperationMessage)
  Returns or sets the BKTBehaviorOperationMessage parameter.
 
    [**BKTSpecificationTree**](#BKTSpecificationTree)
  Returns or sets the BKTSpecificationTree parameter.

 ## Method Index
 
    [**GetBKTAccessRightsInfo**](#GetBKTAccessRightsInfo)
   Retrieves environment informations for the BKTAccessRights parameter.
 
    [**GetBKTBehaviorOperationMessageInfo**](#GetBKTBehaviorOperationMessageInfo)
   Retrieves environment informations for the BKTBehaviorOperationMessage parameter.
 
    [**GetBKTSpecificationTreeInfo**](#GetBKTSpecificationTreeInfo)
   Retrieves environment informations for the BKTSpecificationTree parameter.
 
    [**SetBKTAccessRightsLock**](#SetBKTAccessRightsLock)
  Locks or unlocks the BKTAccessRights parameter.
 
    [**SetBKTBehaviorOperationMessageLock**](#SetBKTBehaviorOperationMessageLock)
  Locks or unlocks the BKTBehaviorOperationMessage parameter.
 
    [**SetBKTSpecificationTreeLock**](#SetBKTSpecificationTreeLock)
  Locks or unlocks the BKTSpecificationTree parameter.

 ## Properties   

   **Parameters:**

     iBKTAccessRights
    oBKTAccessRights	**Legal values**:
	  
0 :  User mode
 	  
1:   Administrator mode
 	  
2:   Expert mode

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iBKTBehaviorOperationMessage
    oBKTBehaviorOperationMessage	**Legal values**:
	  
0 :  No operation messages
 	  
1:  with operation messages

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iBKTSpecificationTree
    oBKTSpecificationTree	**Legal values**:
	  
0 : hides behaviors variables
 	  
1:  displays behaviors variables

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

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
