# DLNameSettingAtt (Object)

*** Interface to handle the DLNames.***  

 **Role**: This interface is implemented by a component which
 represents the controller of the DLNames. 
   
This interface defines:
 
 - A method to set each DLName
 - A method to get the value of each DLName
 - A method to lock/unlock each parameter
 - A method to retrieve the informations concerning each parameter
 ---

 ## Property Index
 
    [**DLNameCreationRight**](#DLNameCreationRight)
  Returns or set the right to create new DLNames.
 
    [**RootDLNameCreationRight**](#RootDLNameCreationRight)
  Returns or set the right to create new Root DLNames.

 ## Method Index
 
    [**GetDLName**](#GetDLName)
  Retrieves the mapping between a logical name and the physical path.
 
    [**GetDLNameCreationRightInfo**](#GetDLNameCreationRightInfo)
  Retrieves the state of the parameter DLNameCreationRight.
 
    [**GetDLNameExp**](#GetDLNameExp)
  Retrieves the mapping between a logical name and the physical path.
 
    [**GetDLNameInfo**](#GetDLNameInfo)
  Retrieves the state of the for a given DLName.
 
    [**GetDLNameList**](#GetDLNameList)
  Retrieves the list of the DLNames.
 
    [**GetDLNameSubList**](#GetDLNameSubList)
  Retrieves the list of the Sub-DLNames.
 
    [**GetRootDLNameCreationRightInfo**](#GetRootDLNameCreationRightInfo)
  Retrieves the state of the parameter RootDLNameCreationRight.
 
    [**RemoveDLName**](#RemoveDLName)
  Remove a logical name.
 
    [**RenameDLName**](#RenameDLName)
  Rename an existing DLName.
 
    [**SetDLName**](#SetDLName)
  Sets the mapping between a logical name and the physical path.
 
    [**SetDLNameCreationRightLock**](#SetDLNameCreationRightLock)
  Locks or unlocks the parameter DLNameCreationRight.
 
    [**SetDLNameLock**](#SetDLNameLock)
   Locks or unlocks the DLName.
 
    [**SetRootDLNameCreationRightLock**](#SetRootDLNameCreationRightLock)
  Locks or unlocks the parameter RootDLNameCreationRight.

 ## Properties   

 ## Methods   

   **Parameters:**

     iDLName
   	the logical name.
 
     oRealNameUnix
   	the real physical path corresponding to the logical name on Unix.
 
     oRealNameNT
   	the real physical path corresponding to the logical name on Windows.

     iFather
   	if applicable the Name of the parent DLName

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDLName
   	the logical name.
 
     oRealNameUnix
   	the real physical path corresponding to the logical name on Unix.
 
     oRealNameNT
   	the real physical path corresponding to the logical name on Windows.

     iFather
   	if applicable the Name of the parent DLName

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDLName
   	 a DLname.
 
     ioAdminLevel
    [inout]   The administration leve that defines the value used when resetting the
   setting parameter.

     **Default value** if the DLName  has never been defined in the 
         administration concatenation.
	   **Admin Level n** if the setting parameter has been 
         administered,   
where n is an integer starting from 0 representing 
         the rank of the administration level.

     ioLocked
    [inout]   A character string to indicate whether the parameter is locked and the level
   of administration where the locking has been proceeded.
   **Legal values**: 
   
     **Locked at Admin Level n** if the setting parameter is locked by 
            then administration level n,   
where n is an integer starting 
            from 0. 
     **Upper Locked** if the setting parameter is locked by the current 
            administration level
     - **Unlocked** if the setting parameter is not locked

   **Returns:** 
    **True** to indicate that the DLName value has been defined at the 
    current administrator or user level. This is only possible with unlocked 
    DLNames.
    **False** means that the DLName is inherited from the administration.

   **Parameters:**

     oTabDLName
         a CATSafeArrayVariant of CATBSTR of nb elements. 

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDLName
         The Father DLName. if iDLName=NULL all DLNames created at the root level
      are return.
 
     oNbDLname
   	The number of defined DLNames.
 
     oTabDLName
   	The array of DLNames

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
	  
E_OUTOFMEMORY: on allocation failure
 	  
E_FAIL:  on other failures

   **Parameters:**

     iDLName
   	the logical name.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDLName
   	the logical name to rename.
 
     iNewName
   	the new logical name.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDLName
   	the logical name.
 
     oRealNameUnix
   	the real physical path corresponding to the logical name on Unix.
 
     oRealNameNT
   	the real physical path corresponding to the logical name on Windows.
 
     iFather
   	if applicable the Name of the parent DLName
 
     iVerifDirectory
   	if VerifDirectory is set the existence of the directory on the current
      platform will be check.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDLname
         the DLname to be locked.
 
     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure
