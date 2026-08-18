# AsmGeneralSettingAtt (Object)

***   Represents the Assembly General setting controller object.***  

 **Role**: the Assembly General setting controller object 
 deals with the setting parameters displayed in the Assembly General
 property page.
 To access this property page:
 
  - Click the **Options** command in the **Tools** menu
  - Click + left of Mechanical Design to unfold the workbench list   
  - Click Assembly Design: General tab
 ---

 ## Property Index
 
    [**AutoSwitchToDesignMode**](#AutoSwitchToDesignMode)
  Returns or sets the implicit switch from visualization mode to design mode setting parameter .
 
    [**AutoUpdateMode**](#AutoUpdateMode)
  Returns or sets the automatic update setting parameter.
 
    [**MoveWithFixTExtendMode**](#MoveWithFixTExtendMode)
  Returns or sets the setting parameter managing the extension of a move 
 to the components involved in a FixTogether.
 
    [**UpdateStatusMode**](#UpdateStatusMode)
  Returns or sets the update status computation setting parameter.

 ## Method Index
 
    [**GetAutoSwitchToDesignModeInfo**](#GetAutoSwitchToDesignModeInfo)
  Retrieves the state of the implicit switch from visualization mode to design mode setting parameter.
 
    [**GetAutoUpdateModeInfo**](#GetAutoUpdateModeInfo)
  Retrieves informations about the automatic update setting parameter.
 
    [**GetMoveWithFixTExtendModeInfo**](#GetMoveWithFixTExtendModeInfo)
  Retrieves the state of the setting parameter managing the extension of a move 
 to the components involved in a FixTogether.
 
    [**GetUpdateStatusModeInfo**](#GetUpdateStatusModeInfo)
  Retrieves informations about the update status computation setting parameter.
 
    [**SetAutoSwitchToDesignModeLock**](#SetAutoSwitchToDesignModeLock)
    Locks or unlocks the implicit switch from visualization mode to design mode setting parameter.
 
    [**SetAutoUpdateModeLock**](#SetAutoUpdateModeLock)
  Locks or unlocks the automatic update setting parameter.
 
    [**SetMoveWithFixTExtendModeLock**](#SetMoveWithFixTExtendModeLock)
    Locks or unlocks the setting parameter managing the extension of a move 
 to the components involved in a FixTogether.
 
    [**SetUpdateStatusModeLock**](#SetUpdateStatusModeLock)
    Locks or unlocks the update status computation setting parameter.

 ## Properties   

 **Example:**
 
 The following example retrieves the implicit switch setting parameter of
 AsmGeneralSettingAtt1 in SwitchMode and enables the switch


 **Example:**
 
 The following example retrieves the automatic update setting parameter of
 AsmGeneralSettingAtt1 in UpdateMode and sets
 the mode to manual update.


 **Example:**
 
 The following example retrieves the move setting parameter of
 AsmGeneralSettingAtt1 in MoveMode and sets it to Always


 **Example:**
 
 The following example retrieves the update status computation setting parameter of
 AsmGeneralSettingAtt1 in StatusMode and sets
 the mode to automatic computation.


 ## Methods   
