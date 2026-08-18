# SettingRepository (Object)

*** Represents the base object to handle the parameters of a setting***  

---

 ## Method Index
 
    [**GetAttr**](#GetAttr)
  Retieves a attribute.
 
    [**GetAttrArray**](#GetAttrArray)
  Retieves a attribute of type array

    [**GetAttrInfo**](#GetAttrInfo)
   Retrieves environment informations for the given attribute.
 
    [**PutAttr**](#PutAttr)
  Sets an attribute of type array.
 
    [**PutAttrArray**](#PutAttrArray)
  Sets an attribute of type array.
 
    [**SetAttrLock**](#SetAttrLock)
   Locks or unlocks an attribute.

 ## Methods   

   **Parameters:**

     iAttrName
   	 the attribute name
 
     oAttr
          a CATVariant

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iAttrName
   	 the attribute name
 
     oArray
          a CATSafeArrayVariant

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iAttrName
    [in]        the attribute name.
 
     ioAdminLevel
    [inout]   The administration level that defines the value used when resetting the
   setting parameter.

     **Default value** if the setting parameter has never been explicitly
         set in the administration concatenation.
	   **Set at Admin Level n** if the setting parameter has been 
         administered,   
where n is an integer starting from 0 representing 
         the rank of the administration level.

     ioLocked
    [inout]   A character string to indicate whether the parameter is locked and the 
   level of administration where the locking has been proceeded.
   **Legal values**: 
   
     **Locked at Admin Level n** if the setting parameter is locked by 
            then administration level n,   
where n is an integer starting 
            from 0. The setting parameter can not be modified at the current
            level.
     **Locked** if the setting parameter is locked by the current 
            administration level. Only an admistrator can get this value.
     - **Unlocked** if the setting parameter is not locked

     oModified
    [out]    **True** to indicate that the setting parameter value has been 
    explicitely modified  at the current administrator or user level.
    This is only possible with unlocked parameters.
    **False** means that it inherits the administered value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iAttrName
   	 the attribute name
 
     iArray
          a CATSafeArrayVariant.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iAttrName
   	 the attribute name
 
     iArray
          a CATSafeArrayVariant.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iAttrName
    [in]   the attribute name.
 
     iLocked
    [in]    A flag to indicate whether the attribute setting parameter should be 
   locked.
   **Legal values**: True to lock, and False to unlock.

---
