# LicenseSettingAtt (Object)

*** Interface to handle the licensing settings.***  

 **Role**: This interface is implemented by a component which
 represents the controller of the static Licenses. 
   
To access this property page:
 - Click the Options command in the Tools menu
 - Click General
 - Click the Licensing Property Page
   
This interface defines:
 - A method to set each License
 - A method to get the value of each License
 - A method to lock/unlock each parameter
 - A method to retrieve the information concerning each parameter---

 ## Property Index
 
    [**DemoMode**](#DemoMode)
  Retrieves or Sets the demo mode.
 
    [**Frequency**](#Frequency)
  Retrieves or Sets the contact frequency.
 
    [**NodelockAlert**](#NodelockAlert)
  Retrieves or Sets the license expiry alert.
 
    [**ServerTimeOut**](#ServerTimeOut)
  Retrieves or Sets the server time out.
 
    [**ShowLicense**](#ShowLicense)
  Retrieves or Sets the show license .

 ## Method Index
 
    [**GetDemoModeInfo**](#GetDemoModeInfo)
   Retrieves information about the DemoMode setting parameter.
 
    [**GetFrequencyInfo**](#GetFrequencyInfo)
   Retrieves information about the Frequency setting parameter.
 
    [**GetGrantedLicensesList**](#GetGrantedLicensesList)

    [**GetLicense**](#GetLicense)
  Retrieves the value of the license.
 
    [**GetLicenseInfo**](#GetLicenseInfo)
   Retrieves information about the License setting parameter.
 
    [**GetLicensesList**](#GetLicensesList)
  Retrieves the list of the requested or locked licenses.
 
    [**GetLicensesListInfo**](#GetLicensesListInfo)
   Retrieves information about the LicensesList setting parameter.
 
    [**GetNodelockAlertInfo**](#GetNodelockAlertInfo)
   Retrieves information about the license expiry alert setting parameter.
 
    [**GetServerTimeOutInfo**](#GetServerTimeOutInfo)
   Retrieves information about the TimeOut setting parameter.
 
    [**GetShowLicenseInfo**](#GetShowLicenseInfo)
   Retrieves information about the ShowLicense setting parameter.
 
    [**SetDemoModeLock**](#SetDemoModeLock)
   Locks or unlocks the DemoMode setting parameter.
 
    [**SetFrequencyLock**](#SetFrequencyLock)
   Locks or unlocks the Frequency setting parameter.
 
    [**SetLicense**](#SetLicense)
  Sets the License.
 
    [**SetLicenseLock**](#SetLicenseLock)
   Locks or unlocks the License setting parameter.
 
    [**SetLicensesListLock**](#SetLicensesListLock)
   Locks or unlocks the LicensesList setting parameter.
 
    [**SetNodelockAlertLock**](#SetNodelockAlertLock)
   Locks or unlocks the license expiry alert setting parameter.
 
    [**SetServerTimeOutLock**](#SetServerTimeOutLock)
   Locks or unlocks the TimeOut setting parameter.
 
    [**SetShowLicenseLock**](#SetShowLicenseLock)
   Locks or unlocks the ShowLicense setting parameter.

 ## Properties   

 ## Methods   

   **Deprecated:** 
    V5R15 CATSysLicenseSettingAtt#GetLicensesList

   **Parameters:**

     iLicense
    the name of the License: "PMG.prd", "_MD2.slt+", "_MD2.slt+GSD" for example.
   
"PMG.prd" represent the license of the product PMG.
   
"_MD2.slt+" represent the license of the solution MD2.
   
"_MD2.slt+GSD" represent the license of the solution MD2, with the
 AddOn product GSD.

   **Returns:** 
   	the value of the License:
     
 NotRequested :   License is not Requested
 	  
 key :  the name of the license, the default available license has been chosen by the user. License is Requested.
    
 License Number : a specific license number has been chosen by the user. License is Requested.

   **Parameters:**

     iDefaultLicenses
     If iDefaultLicenses!=0 and the settings are empty, returns the default licenses,
  that is, the visible nodolocked licenses.
  If iDefaultLicenses == 0 and the settings are empty, returns the selected licenses
 (not yet stored, because not yet validated by OK button). 

   **Returns:** 
   	The array of Licenses.
	- character meaning in license name:
   - "_": internal notation for a license configuration
   - "+": you chose "Any license" mode, example of returned value: _ME1.slt+FS1
	When the return value is a serial number (_ME1.slt_SerialNumber), you have chosen the "Explicit"
	license mode. In this case the add on product is not indicated in the license name.

   **Parameters:**

     ioAdminLevel:
     Level of administrator.
 
     ioLock:
    Locked/Unlocked.

   **Returns:** 
    False
   
Information returned in the dump:
 - Parameter 1 : "Value taken in case of reset" : useless. Default value : "Default value" 
 - Parameter 2 : "Locking state" value : unlocked / locked / locked at Admin Level n 
 - Parameter 3 : "Returned value" : useless, default value : False 
   
Refer to 
 for a detailed description.

   **Parameters:**

     iLicense
    the name of the License: "PMG.prd", "_MD2.slt+", "_MD2.slt+GSD" for example.
   
"PMG.prd" represent the license of the product PMG.
   
"_MD2.slt+" represent the license of the solution MD2.
   
"_MD2.slt+GSD" represent the license of the solution MD2, with the
  AddOn product GSD.
 
     iValue
      
the value of the License:
   
 NotRequested :   License is not Requested
   
 key :  the name of the license, the default available license has been chosen by the user. License is Requested.
   
 License Number : a specific license number has been chosen by the user. License is Requested.

   **Parameters:**

     iLock
   	the locking operation to be performed:
	  
True:   to lock the parameter.
 	  
False:   to unlock the parameter.
   
Refer to 

 for a detailed description.
