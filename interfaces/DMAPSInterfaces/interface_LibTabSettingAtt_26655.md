# LibTabSettingAtt (Object)

*** ***  

---

 ## Method Index
 
    [**GetIDUniqueSetting**](#GetIDUniqueSetting)
  Retrieves the option which enables to check ID uniqueness amongst sibling processes
 **Role**: Retrieves the option which enables to check ID uniqueness amongst sibling processes

    [**GetIDUniqueSettingInfo**](#GetIDUniqueSettingInfo)
   Retrieves environment informations for the 'Unique Check' parameter.
 
    [**GetListOfLibraryFilePath**](#GetListOfLibraryFilePath)
  Retrieves the List of Libraries that are used in the Process document
 **Role**: Retrieves the List of Libraries that are used in the Process document

    [**GetListOfLibraryFilePathInfo**](#GetListOfLibraryFilePathInfo)
   Retrieves the information about the list of libraries path that are used
 in the Process document
 **Role**:Retrieves the information about the list of libraries path that are used
 in the Process document

    [**GetProcessIDScript**](#GetProcessIDScript)
  Retrieves the path of custom VB script to generate process ID
 **Role**: Retrieves the path of custom VB script to generate process ID

    [**GetProcessIDScriptInfo**](#GetProcessIDScriptInfo)
   Retrieves the information about the custom VB script path that are used
 in the Process document
 **Role**:Retrieves the information about the custom VB script path that are used
 in the Process document

    [**PutListOfLibraryFilePath**](#PutListOfLibraryFilePath)
  Sets a List of Libraries that are used in the Process document
 **Role**: Sets the List of Libraries that are used in the Process document

    [**SetIDUniqueSetting**](#SetIDUniqueSetting)
  Sets the option which enables to check ID uniqueness amongst sibling processes
 **Role**: Sets the option which enables to check ID uniqueness amongst sibling processes

    [**SetIDUniqueSettingLock**](#SetIDUniqueSettingLock)
   Locks or unlocks the "Unique Check" parameter.
 
    [**SetListOfLibraryFilePathLock**](#SetListOfLibraryFilePathLock)
  Locks or unlocks the list of libraries to be used
 **Role**:Locks or unlocks the "list of libraries"  parameter if it is possible
 in the current administrative context.
 
    [**SetProcessIDScript**](#SetProcessIDScript)
  Sets the path of custom VB script to generate process ID
 **Role**: Sets the path of custom VB script to generate process ID

    [**SetProcessIDScriptLock**](#SetProcessIDScriptLock)
   Locks or unlocks the "Custom VB Script" parameter.

 ## Methods   

   **Parameters:**

     oIsUnique
   	Flag indicating whether the check should be enabled or not

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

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

     ioPath
          a CATSafeArrayVariant of CATBSTR that has the list of libraries

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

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

     oPath
   	The output path of the custom VB script

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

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

     iPath
          a CATSafeArrayVariant of CATBSTR that has the list of libraries.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     isUnique
   	Sets the option to enable uniqueness check or not

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0:   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Parameters:**

     iPath
   	Path of the custom VB script to be set

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
1 :   to lock the parameter.
 	  
0:   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

---
