# MigrBatchSettingAtt (Object)

 Represents the object to handle the setting parameters of the "Migration Batch" 
 tab page.  

 **Role**: This interface is implemented by a component named
 CATV4IMigrBatchSettingCtrl which represents the controller of the Setting. 
 The setting parameters of the tab are the following:
  
 - "Format"
 - "V4 Part Definition"
 - "Conversion Mode" 
 - "Display Report Attribute" 
 - "Initial Drawing Path "	
 - "Projection of Space for transparent views"
 - "Mapping Files Location for Saving "
 - "Specified Directory "
 - "Mapping Files Location for Retrieving "
 - "Interface Name"
 
 To access this property page:
 
  - Click the **Options** command in the **Tools** menu
  - Click + left of General to unfold the workbench list   
  - Click Compatibility
  - Click on the Migration Batch tabpage

This interface defines:
 
 - A method to get each parameter
 - A method to set the value of each parameter
 - A method to lock/unlock each parameter
 - A method to retrieve the informations concerning each parameter
 ---

 ## Property Index
 
    [**Affiche_Attribut**](#Affiche_Attribut)
  Retrieves or sets the state of the "Display Report Attribute" setting parameter.
 
    [**Mapping_File_Save_Mode**](#Mapping_File_Save_Mode)
  Retrieves or sets the state of the "Mapping Files Location for Saving" setting
 parameter.
 
    [**Mapping_Saving_File**](#Mapping_Saving_File)
  Retrieves or sets the state of the "Specified Directory" setting parameter.
 
    [**Migration_Format**](#Migration_Format)
  Retrieves or sets the state of the "Format" setting parameter.
 
    [**Migration_Interface**](#Migration_Interface)
  Retrieves or sets the "Migration Interace" setting parameter.
 
    [**Migration_Type**](#Migration_Type)
  Retrieves or sets the state of the "Conversion Mode" setting parameter.
 
    [**Search_List_Size**](#Search_List_Size)
  Retrieves or sets the size of the "Mapping Files Location for Retrieving" list.
 
    [**StartUp_Model_For_Drawing**](#StartUp_Model_For_Drawing)
  Retrieves or sets the state of the "Initial Drawing Path" setting parameter.
 
    [**V4_Part_Definition**](#V4_Part_Definition)
  Retrieves or sets the state of the "V4 Part Definition" setting parameter.
 
    [**Visu_Mode_2D**](#Visu_Mode_2D)
  Retrieves or sets the state of the "Projection of Space for transparent views"
 setting parameter.

 ## Method Index
 
    [**GetAffiche_AttributInfo**](#GetAffiche_AttributInfo)
   Retrieves information about the "Display Report Attribute" setting parameter.
 
    [**GetMapping_File_Save_ModeInfo**](#GetMapping_File_Save_ModeInfo)
   Retrieves information about the "Mapping Files Location for Saving" setting parameter.
 
    [**GetMapping_Saving_FileInfo**](#GetMapping_Saving_FileInfo)
   Retrieves information about the "Specified Directory" setting parameter.
 
    [**GetMigration_FormatInfo**](#GetMigration_FormatInfo)
   Retrieves information about the "Format" setting parameter.
 
    [**GetMigration_InterfaceInfo**](#GetMigration_InterfaceInfo)
   Retrieves information about the "Migration Interface" setting parameter.
 
    [**GetMigration_TypeInfo**](#GetMigration_TypeInfo)
   Retrieves information about the "Conversion" setting parameter.
 
    [**GetSearch_Mapping_List**](#GetSearch_Mapping_List)
  Retrieves the state of the "Mapping Files Location for Retrieving" setting
 parameter.
 
    [**GetStartUp_Model_For_DrawingInfo**](#GetStartUp_Model_For_DrawingInfo)
   Retrieves information about the "Initial Drawing Path" setting parameter.
 
    [**GetV4_Part_DefinitionInfo**](#GetV4_Part_DefinitionInfo)
   Retrieves information about the "V4 Part Definition" setting parameter.
 
    [**GetVisu_Mode_2DInfo**](#GetVisu_Mode_2DInfo)
   Retrieves information about the "Projection of Space for transparent views" 
 setting parameter.
 
    [**PutSearch_Mapping_List**](#PutSearch_Mapping_List)
  Sets the state of the "Mapping Files Location for Retrieving" setting
 parameter.
 
    [**SetAffiche_AttributLock**](#SetAffiche_AttributLock)
   Locks or unlocks the "Display Report Attribute" setting parameter.
 
    [**SetMapping_File_Save_ModeLock**](#SetMapping_File_Save_ModeLock)
   Locks or unlocks the "Mapping Files Location for Saving" setting parameter.
 
    [**SetMapping_Saving_FileLock**](#SetMapping_Saving_FileLock)
   Locks or unlocks the "Specified Directory" setting parameter.
 
    [**SetMigration_FormatLock**](#SetMigration_FormatLock)
   Locks or unlocks the "Format" setting parameter.
 
    [**SetMigration_InterfaceLock**](#SetMigration_InterfaceLock)
   Locks or unlocks the "Migration Interface" setting parameter.
 
    [**SetMigration_TypeLock**](#SetMigration_TypeLock)
   Locks or unlocks the "Conversion" setting parameter.
 
    [**SetStartUp_Model_For_DrawingLock**](#SetStartUp_Model_For_DrawingLock)
   Locks or unlocks the "Initial Drawing Path" setting parameter.
 
    [**SetV4_Part_DefinitionLock**](#SetV4_Part_DefinitionLock)
   Locks or unlocks the "V4 Part Definition" setting parameter.
 
    [**SetVisu_Mode_2DLock**](#SetVisu_Mode_2DLock)
   Locks or unlocks the "Projection of Space for transparent views" setting parameter.

 ## Properties   

 ## Methods   
