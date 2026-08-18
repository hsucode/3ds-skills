# SettingController (Object)

*** Represents the base object for setting controllers.***  

 **Role**: A setting controller manages all or
 only a part of the parameters available in a property page of the dialog
 displayed using the Options command of the Tools menu.
 Each setting parameter may be represented by one or several setting attribute 
 in the underlying setting repository.
 All setting controllers share the five methods of the SettingController 
 object to deal with the whole set, or a subset of the setting attributes:
 
  - `Commit` to make a memory copy of the setting attribute values
  - `Rollback` to restore the last memory copy of the setting attribute values
  - `ResetToAdminValues` to restore the administered values of all the attributes
  - `ResetToAdminValuesByName` to restore the administered values of a subset of the attributes
  - `SaveRepository` to make a persistent copy of the setting attribute values on file.
 
 In addition, each setting controller exposes four methods per setting parameter:
 two methods to access the setting attribute values, that usually make up a 
 read/write property if the setting parameter is represented by a single setting
 attribute, a method to manage the setting parameter lock, and a method to 
 retrieve the state of the setting parameter. The first two methods are 
 parameter-specific and are fully described in the setting controller object 
 that managing the setting parameter. 
 The last two methods have always the same signature and the same behavior 
 whatever the setting parameter.
 They are described below.
 PARAMETER is used in place of the actual setting parameter name.
 
 **Managing the Setting Parameter Lock**

 Locks or unlocks the PARAMETER setting parameter.
 **Role**: Locking a setting parameter prevents the end user, or the 
 administrators below the current one, from changing the setting parameter value.
 Locking or unlocking the PARAMETER setting parameter is an administrator task 
 and is possible  when running a session in the administration mode only.
 
 **Parameters**

 `iLocked`
 [in] A flag to indicate whether the PARAMETER setting parameter
   should be locked.
   **Legal values**: `True` to lock, and `False` to unlock.

 **Retrieving the Setting Parameter State**

 Retrieves information about the PARAMETER setting parameter.
 **Role**: This information defines the state of the setting parameter and is made up of:
 
 - The administration level that sets the current value or the value used to reset it
 - The administration level that has locked the setting parameter.
 - A flag to indicate whether the setting parameter was modified.

 **Parameters**

 `ioAdminLevel`
 [inout]
   The administration leve that defines the value used when resetting the
   setting parameter.

     **Default value** if the setting parameter has never been explicitly
         set in the administration concatenation.
	   **Set at Admin Level n** if the setting parameter has been 
         administered,   
where n is an integer starting from 0 representing 
         the rank of the administration level.

 `ioLocked`
 [inout]
   A character string to indicate whether the parameter is locked and the level
   of administration where the locking has been proceeded.
   **Legal values**: 
   
     **Locked at Admin Level n** if the setting parameter is locked by 
            then administration level n,   
where n is an integer starting 
            from 0. The setting parameter can not be modified at the current
            level.
     **Locked** if the setting parameter is locked by the current 
            administration level. Only an admistrator can get this value.
     - **Unlocked** if the setting parameter is not locked

 **Returns**
 **True** to indicate that the setting parameter value has been 
    explicitely modified  at the current administrator or user level.
    This is only possible with unlocked parameters.
    **False** means that it inherits the administered value.

 ---

 ## Method Index
 
    [**Commit**](#Commit)
  Makes a memory copy of the setting attribute values.
 
    [**ResetToAdminValues**](#ResetToAdminValues)
  Restores the administrated values of the all attributes.
 
    [**ResetToAdminValuesByName**](#ResetToAdminValuesByName)
  Restores the administrated values of a subset of the attributes.
 
    [**Rollback**](#Rollback)
  Restores the last memory copy of the setting attribute values.
 
    [**SaveRepository**](#SaveRepository)
  Makes a persistent copy of the setting attribute values on file.

 ## Methods   

   **Parameters:**

     iAttList
     The attribute subset to which the administrated values are to be restored
