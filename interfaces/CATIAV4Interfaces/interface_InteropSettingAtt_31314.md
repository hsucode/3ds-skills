# InteropSettingAtt (Object)

 Represents the object to handle the setting parameters of the "V4 Data Reading" 
 tab page.  

 **Role**: This interface is implemented by a component named
 CATV4IInteropSettingCtrl which represents the controller of the Setting. 
 The setting parameters of the tab are the following:
  
 - "Display only elements with Sensitive Attribute"
 - "Display 3D elements labels"
 - "Open in Light Mode: 2D Data are not taken into account" 
 - "Reading Code page"
 - "PROJECT File Path"
 - "DLNAME"
 - "Prj Warn"
 - "Characters Equivalence Table Path"
 
 To access this property page:
 
  - Click the **Options** command in the **Tools** menu
  - Click + left of General to unfold the workbench list   
  - Click Compatibility

This interface defines:
 
 - A method to get each parameter
 - A method to set the value of each parameter
 - A method to lock/unlock each parameter
 - A method to retrieve the informations concerning each parameter
 ---

 ## Property Index
 
    [**Code_page**](#Code_page)
  Retrieves or sets the value of the "Reading Code page" setting parameter.
 
    [**Conversion_Table**](#Conversion_Table)
  Retrieves the location of the "Characters Equivalence Table Path" setting parameter.
 
    [**DisplayMode**](#DisplayMode)
  Retrieves or sets the state of the "Display only elements with Sensitive Attribute" 
 setting parameter.
 
    [**DisplayV4Text3D**](#DisplayV4Text3D)
  Retrieves or sets the state of the "Display 3D elements labels" setting parameter.
 
    [**Dlname**](#Dlname)
  Retrieves or sets the "DLNAME" setting parameter.
 
    [**Draw**](#Draw)
  Retrieves or sets the state of the "Open in Light Mode: 2D Data are not taken into
 account" setting parameter.
 
    [**PROJECT_File_Path**](#PROJECT_File_Path)
  Retrieves or sets the value of the "PROJECT File Path" setting parameter.

 ## Method Index
 
    [**GetCode_pageInfo**](#GetCode_pageInfo)
   Retrieves information about the "Reading Code page" setting parameter.
 
    [**GetConversion_TableInfo**](#GetConversion_TableInfo)
   Retrieves information about the "Characters Equivalence Table Path" setting parameter.
 
    [**GetDisplayModeInfo**](#GetDisplayModeInfo)
   Retrieves information about the "Display only elements with Sensitive Attribute"
 setting parameter.
 
    [**GetDisplayV4Text3DInfo**](#GetDisplayV4Text3DInfo)
   Retrieves information about the "Display 3D elements labels" setting parameter.
 
    [**GetDlnameInfo**](#GetDlnameInfo)
   Retrieves information about the "DlNAME" setting parameter.
 
    [**GetDrawInfo**](#GetDrawInfo)
   Retrieves information about the "Open in Light Mode: 2D Data are not taken into
 account" setting parameter.
 
    [**GetPROJECT_File_PathInfo**](#GetPROJECT_File_PathInfo)
   Retrieves information about the "PROJECT File Path" setting parameter.
 
    [**SetCode_pageLock**](#SetCode_pageLock)
   Locks or unlocks the "Reading Code page" setting parameter.
 
    [**SetConversion_TableLock**](#SetConversion_TableLock)
   Locks or unlocks the "Characters Equivalence Table Path"  setting parameter.
 
    [**SetDisplayModeLock**](#SetDisplayModeLock)
   Retrieves information about the "Display only elements with Sensitive Attribute"
 setting parameter.
 
    [**SetDisplayV4Text3DLock**](#SetDisplayV4Text3DLock)
   Locks or unlocks the "Display 3D elements labels" setting parameter.
 
    [**SetDlnameLock**](#SetDlnameLock)
   Locks or unlocks the "DLNAME" setting parameter.
 
    [**SetDrawLock**](#SetDrawLock)
   Locks or unlocks the "Open in Light Mode: 2D Data are not taken into
 account" setting parameter.
 
    [**SetPROJECT_File_PathLock**](#SetPROJECT_File_PathLock)
   Locks or unlocks the "PROJECT File Path" setting parameter.

 ## Properties   

 ## Methods   
