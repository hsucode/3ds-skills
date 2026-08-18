# PrintersSettingAtt (Object)

*** Represents a setting controller for the printer settings.***  

 **Role**: This interface is implemented by a component which
 represents the controller of the printer settings.---

 ## Method Index
 
    [**AddPrinterDirectory**](#AddPrinterDirectory)
  Add a printer file directory to printer directories list and define its state.
 
    [**AddPrinterGroup**](#AddPrinterGroup)
  Add a printer group and define the printers included in this group.
 
    [**GetDriverConfigurationPath**](#GetDriverConfigurationPath)
  Returns the driver configuration file.
 
    [**GetDriverConfigurationPathInfo**](#GetDriverConfigurationPathInfo)
  Retrieves environment informations for the driver configuration file.
 
    [**GetNewPrinterDirectory**](#GetNewPrinterDirectory)
  Returns the directory where new printers will be added.
 
    [**GetNewPrinterDirectoryInfo**](#GetNewPrinterDirectoryInfo)
  Retrieves environment informations for the directory where printers will be added.
 
    [**GetPrinterArrayForGroup**](#GetPrinterArrayForGroup)
  Returns the definition of the printer group.
 
    [**GetPrinterDirectories**](#GetPrinterDirectories)
  Returns the directories of printer files.
 
    [**GetPrinterDirectoriesInfo**](#GetPrinterDirectoriesInfo)
  Retrieves environment informations for the directories of printer files and their states.
 
    [**GetPrinterDirectoryState**](#GetPrinterDirectoryState)
  Returns the state of the directory of printer files.
 
    [**GetPrinterGroups**](#GetPrinterGroups)
  Returns the printer groups.
 
    [**GetPrinterGroupsInfo**](#GetPrinterGroupsInfo)
  Retrieves environment informations for the definition of each printer group.
 
    [**ModifyPrinterArrayForGroup**](#ModifyPrinterArrayForGroup)
  Modify a printer group: redefine the array of printers included in this group.
 
    [**ModifyPrinterDirectoryState**](#ModifyPrinterDirectoryState)
  Modify a printer file directory state.
 
    [**RemoveAllPrinterDirectories**](#RemoveAllPrinterDirectories)
  Remove all the directories including printer files.
 
    [**RemoveAllPrinterGroups**](#RemoveAllPrinterGroups)
  Remove all the groups of printers.
 
    [**RemovePrinterDirectory**](#RemovePrinterDirectory)
  Remove a directory of printer files from the directories list.
 
    [**RemovePrinterGroup**](#RemovePrinterGroup)
  Remove a group of printers.
 
    [**SetDriverConfigurationPath**](#SetDriverConfigurationPath)
  Sets the driver configuration file.
 
    [**SetDriverConfigurationPathLock**](#SetDriverConfigurationPathLock)
  Locks or unlocks the driver configuration file.
 
    [**SetNewPrinterDirectory**](#SetNewPrinterDirectory)
  Sets the directory where new printers will be added.
 
    [**SetNewPrinterDirectoryLock**](#SetNewPrinterDirectoryLock)
  Locks or unlocks the directory where printers will be added.
 
    [**SetPrinterDirectoriesLock**](#SetPrinterDirectoriesLock)
  Locks or unlocks the directories of printer files and their states.
 
    [**SetPrinterGroupsLock**](#SetPrinterGroupsLock)
  Locks or unlocks the definition of each printer group.

 ## Methods   

   **Parameters:**

     iPrinterDir
     directory where some 3DPLM printers are defined.
    
The printers defined in this directory will be available for each user. 
 
     iPrinterDirState
      printer directory state.
    
Each directory can be protected to prevent user access to the printers it contains.
    
The state could be protect or free.
    
If the state is CatPrinterDirProtect, the parameters of each printer included in the directory 
  cannot be changed.
    
If the state is CatPrinterDirFree, the parameters of each printer included in the directory 
  can be changed, and the printers can be removed.
      **Legal values**:
        
CatPrinterDirProtect : the printers included in the directory are protected.
        
CatPrinterDirFree : the printers included in the directory are free.

   **Parameters:**

     iPrinterGroupName
      printer group name
 
     iPrinterNames
     array of printers included in the group.

   **Parameters:**

     oDriverCfgPath
      path of the driver configuration file

   **Parameters:**

     oAdminLevel
          If the parameter is locked, oAdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, oAdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
         Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     oNewPrinterDir
      directory to add new printers
  **Role**: Each new printer created by an user is added in this directory.

   **Parameters:**

     oAdminLevel
          If the parameter is locked, oAdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, oAdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
         Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     iPrinterGroupName
      printer group name

   **Returns:** 
     array of printers included in the group.

   **Returns:** 
     array of directories where 3DPLM printers are defined.

   **Parameters:**

     oAdminLevel
          If the parameter is locked, oAdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, oAdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
         Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     iPrinterDir
      directory where some 3DPLM printers are defined.

   **Returns:** 
     printer directory state.
    
Each directory can be protected to prevent user access to the printers it contains.
    
The state could be protect or free.
    
If the state is CatPrinterDirProtect, the parameters of each printer included in the directory 
  cannot be changed.
    
If the state is CatPrinterDirFree, the parameters of each printer included in the directory 
  can be changed, and the printers can be removed.
      **Legal values**:
        
CatPrinterDirProtect : the printers included in the directory are protected.
        
CatPrinterDirFree : the printers included in the directory are free.

   **Returns:** 
     array of printer group names

   **Parameters:**

     oAdminLevel
          If the parameter is locked, oAdminLevel gives the administration
       level that imposes the value of the parameter.
         
If the parameter is not locked, oAdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
         Indicates if the parameter has been locked.

   **Returns:** 
         Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     iPrinterGroupName
      printer group name
 
     iPrinterNames
     array of printers included in the group.

   **Parameters:**

     iPrinterDir
     directory where some 3DPLM printers are defined.
 
     iPrinterDirState
      printer directory state.
    
Each directory can be protected to prevent user access to the printers it contains.
    
The state could be protect or free.
    
If the state is CatPrinterDirProtect, the parameters of each printer included in the directory 
  cannot be changed.
    
If the state is CatPrinterDirFree, the parameters of each printer included in the directory 
  can be changed, and the printers can be removed.
      **Legal values**:
        
CatPrinterDirProtect : the printers included in the directory are protected.
        
CatPrinterDirFree : the printers included in the directory are free.

   **Parameters:**

     iPrinterDir
      directory where some 3DPLM printers are defined.

   **Parameters:**

     iPrinterGroupName
      name of the group to remove.

   **Parameters:**

     iDriverCfgPath
      path of the driver configuration file

   **Parameters:**

     iLocked
         the locking operation to be performed
      **Legal values**:
        
TRUE :   to lock the parameter.
        
FALSE:   to unlock the parameter.

   **Parameters:**

     iNewPrinterDir
      directory to add new printers
  **Role**: Each new printer created by an user is added in this directory.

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
