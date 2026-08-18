# DynLicenseSettingAtt (Object)

*** Interface to handle the dynamic licensing settings.***  

 **Role**: This interface is implemented by a component which
 represents the controller of the dynamic Licenses. 
   
To access this property page:
 - Click the Options command in the Tools menu 
 - Click General
 - Click the Shareable Products Property Page
   
This interface defines:
 - A method to lock/unlock each parameter
 - A method to retrieve the information concerning each parameter
  Note that when a license is selected, no information is written in the settings, 
 only the lock status is written in the settings.---

 ## Method Index
 
    [**GetLicense**](#GetLicense)
  The method is not relevant for the settings.
 
    [**GetLicenseInfo**](#GetLicenseInfo)
  Retrieves the state of a given License.
 
    [**GetLicensesList**](#GetLicensesList)
  Retrieves the List of the Licenses.
 
    [**GetLicensesListInfo**](#GetLicensesListInfo)
   Retrieves information about the LicensesList setting locking state (global lock for the LicensesList).
 
    [**SetLicenseLock**](#SetLicenseLock)
   Locks or unlocks the License setting parameter.
 
    [**SetLicensesListLock**](#SetLicensesListLock)
   Locks or unlocks the LicensesList setting parameter.

 ## Methods   

   **Parameters:**

     iLicense
     the name of the License.

   **Returns:** 
   	the value of the License.
    
 License "" 

   **Parameters:**

     iLicense:
    the name of the License.
 
     ioAdminLevel:
    Level of administrator.
 
     ioLocked:
    Locked/Unlocked.

   **Returns:** 
    False.
   
Refer to 
 for a detailed description.   
Dump information:
 -  Parameter 1 : the name of the License.
 -  Parameter 2 : "Default value". 
 -  Parameter 3 : locking state of the licenses Unlocked / Locked / Locked at Admin Level j. 
  Return value : Always false, because the status of the license is not modified,
                     only the lock status is modified.

   **Returns:** 
   	The array of Licenses.

   **Parameters:**

     ioAdminLevel:
    Level of administrator.
 
     ioLocked:
    Locked/Unlocked.

   **Returns:** 
    False.
   
- Parameter values in dump: 
 - Parameter 1 : "Value taken in case of reset" : useless. Default value: "Default value".
 - Parameter 2 : "Locking state" value : unlocked / locked / locked at Admin Level n
 - Parameter 3 : "Returned value" : useless, default value : False
   
Refer to 
 for a detailed description.

   **Parameters:**

     iLicense:
    the name of the License.
 
     iLock
   	the locking operation to be performed:
	  
True:   to lock the parameter.
 	  
False:   to unlock the parameter.
   
Refer to 

 for a detailed description.

   **Parameters:**

     iLock
   	the locking operation to be performed:
	  
True:   to lock the parameter.
 	  
False:   to unlock the parameter.
    
Refer to 

 for a detailed description.

---
