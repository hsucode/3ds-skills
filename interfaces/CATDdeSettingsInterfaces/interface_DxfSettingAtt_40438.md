# DxfSettingAtt (Object)

   Interface dedicated to modify or read the current settings
 corresponding to the DXF Data Exchange (used for DXF or DWG files)
 
 Ensure consistency with the C++ interface to which the work is delegated.  

---

 ## Property Index
 
    [**ExportBlocks**](#ExportBlocks)
   Get the value of the Export Blocks option.
 
    [**ExportDimensionsAsDimensions**](#ExportDimensionsAsDimensions)
   Get the value of the Export Dimensions As Dimensions option.
 
    [**ExportLayerName**](#ExportLayerName)
   Get the value of the Export Layer Name option.
 
    [**ExportMode**](#ExportMode)
   Get the Export Mode option value.
 
    [**ExportSheets**](#ExportSheets)
   Get the Exported Sheets option value.
 
    [**ExportVersion**](#ExportVersion)
   Get the Export Version option value.
 
    [**ExportViewsAsViewports**](#ExportViewsAsViewports)
   Get the value of the Export Views as Viewports option.
 
    [**ImportDftStandard**](#ImportDftStandard)
   Get the name of the Drafting standard, which define 
 the standard of the resulting CATDrawing file.
 
    [**ImportDimensions**](#ImportDimensions)
   Get the Import dimensions option value.
 
    [**ImportDxfStandard**](#ImportDxfStandard)
   Get the name of the Dxf standard, which define the different mapping used at import.
 
    [**ImportEndPoints**](#ImportEndPoints)
   Get the Create End Points option value.
 
    [**ImportKeepModelSpace**](#ImportKeepModelSpace)
   Get the value of the Keep Model Space option.
 
    [**ImportMapLayerOn2DL**](#ImportMapLayerOn2DL)
   Get the value of Map Layer On 2DL sheet option.
 
    [**ImportPaperSpacesInBackground**](#ImportPaperSpacesInBackground)
   Get the value of the Paper Spaces in Background option.
 
    [**ImportScaleDenominator**](#ImportScaleDenominator)
   Get the denominator value of the scale factor.
 
    [**ImportScaleNumerator**](#ImportScaleNumerator)
   Get the numerator value of the scale factor.
 
    [**ImportUnit**](#ImportUnit)
   Get the import unit.

 ## Method Index
 
    [**GetExportBlocksInfo**](#GetExportBlocksInfo)
   Retrieves environment informations for the Export Blocks option.
 
    [**GetExportDimensionsAsDimensionsInfo**](#GetExportDimensionsAsDimensionsInfo)
   Retrieves environment informations for the Export Dimensions As Dimensions option.
 
    [**GetExportLayerNameInfo**](#GetExportLayerNameInfo)
   Retrieves environment informations for the Export Layer Name option.
 
    [**GetExportModeInfo**](#GetExportModeInfo)
   Retrieves environment informations for the Export Mode option.
 
    [**GetExportSheetsInfo**](#GetExportSheetsInfo)
   Retrieves environment informations for the Exported Sheets option.
 
    [**GetExportVersionInfo**](#GetExportVersionInfo)
   Retrieves environment informations for the Export Version option.
 
    [**GetExportViewsAsViewportsInfo**](#GetExportViewsAsViewportsInfo)
   Retrieves environment informations for the Export Views as Viewports option.
 
    [**GetImportDftStandardInfo**](#GetImportDftStandardInfo)
   Retrieves environment informations for the Drafting standard option.
 
    [**GetImportDimensionsInfo**](#GetImportDimensionsInfo)
   Retrieves environment informations for the Import dimensions option.
 
    [**GetImportDxfStandardInfo**](#GetImportDxfStandardInfo)
   Retrieves environment informations for the DXF standard option.
 
    [**GetImportEndPointsInfo**](#GetImportEndPointsInfo)
   Retrieves environment informations for the Create End Points option.
 
    [**GetImportKeepModelSpaceInfo**](#GetImportKeepModelSpaceInfo)
   Retrieves environment informations for the Keep Model Space option.
 
    [**GetImportMapLayerOn2DLInfo**](#GetImportMapLayerOn2DLInfo)
   Retrieves environment informations for Map Layer On 2DL option.
 
    [**GetImportPaperSpacesInBackgroundInfo**](#GetImportPaperSpacesInBackgroundInfo)
   Retrieves environment informations for the Paper Spaces in Background option.
 
    [**GetImportScaleDenominatorInfo**](#GetImportScaleDenominatorInfo)
   Retrieves environment informations for the scale factor's denominator value option.
 
    [**GetImportScaleNumeratorInfo**](#GetImportScaleNumeratorInfo)
   Retrieves environment informations for the scale factor's numerator value option.
 
    [**GetImportUnitInfo**](#GetImportUnitInfo)
   Retrieves environment informations for the import unit option.
 
    [**SetExportBlocksLock**](#SetExportBlocksLock)
   Locks or unlocks the Export Blocks option if the
 operation is allowed in the current administrated environment.
 
    [**SetExportDimensionsAsDimensionsLock**](#SetExportDimensionsAsDimensionsLock)
   Locks or unlocks the Export Dimensions As Dimensions option if the
 operation is allowed in the current administrated environment.
 
    [**SetExportLayerNameLock**](#SetExportLayerNameLock)
   Locks or unlocks the Export Layer Name option if the
 operation is allowed in the current administrated environment.
 
    [**SetExportModeLock**](#SetExportModeLock)
   Locks or unlocks the Export Mode option if the
 operation is allowed in the current administrated environment.
 
    [**SetExportSheetsLock**](#SetExportSheetsLock)
   Locks or unlocks the Exported Sheets option if the
 operation is allowed in the current administrated environment.
 
    [**SetExportVersionLock**](#SetExportVersionLock)
   Locks or unlocks the Export Version option if the
 operation is allowed in the current administrated environment.
 
    [**SetExportViewsAsViewportsLock**](#SetExportViewsAsViewportsLock)
   Locks or unlocks the Export Views as Viewports option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportDftStandardLock**](#SetImportDftStandardLock)
   Locks or unlocks the Drafting standard option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportDimensionsLock**](#SetImportDimensionsLock)
   Locks or unlocks the Import dimensions option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportDxfStandardLock**](#SetImportDxfStandardLock)
   Locks or unlocks the DXF standard option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportEndPointsLock**](#SetImportEndPointsLock)
   Locks or unlocks the Create End Points option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportKeepModelSpaceLock**](#SetImportKeepModelSpaceLock)
   Locks or unlocks the Keep Model Space option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportMapLayerOn2DLLock**](#SetImportMapLayerOn2DLLock)
   Locks or unlocks Map on Layer2DL option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportPaperSpacesInBackgroundLock**](#SetImportPaperSpacesInBackgroundLock)
   Locks or unlocks the Paper Spaces in Background option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportScaleDenominatorLock**](#SetImportScaleDenominatorLock)
   Locks or unlocks the scale factor's denominator value option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportScaleNumeratorLock**](#SetImportScaleNumeratorLock)
   Locks or unlocks the scale factor's numerator value option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportUnitLock**](#SetImportUnitLock)
   Locks or unlocks the import unit option if the
 operation is allowed in the current administrated environment.
 
    [**set_ExportBlocks**](#set_ExportBlocks)
   Set the value of the Export Layer Name option.
 
    [**set_ExportDimensionsAsDimensions**](#set_ExportDimensionsAsDimensions)
   Set the value of the Export Dimensions As Dimensions option.
 
    [**set_ExportLayerName**](#set_ExportLayerName)
   Set the value of the Export Layer Name option.
 
    [**set_ExportMode**](#set_ExportMode)
   Set the Export Mode option value.
 
    [**set_ExportSheets**](#set_ExportSheets)
   set the Exported Sheets option value.
 
    [**set_ExportVersion**](#set_ExportVersion)
   Set the Export Version option value.
 
    [**set_ExportViewsAsViewports**](#set_ExportViewsAsViewports)
   Set the value of the Export Views as Viewports option.
 
    [**set_ImportDftStandard**](#set_ImportDftStandard)
   Set the name of the Drafting standard, which define 
 the standard of the resulting CATDrawing file.
 
    [**set_ImportDimensions**](#set_ImportDimensions)
   Set the Import dimensions option value.
 
    [**set_ImportDxfStandard**](#set_ImportDxfStandard)
   Set the name of the Dxf standard, which define the different mapping used at import.
 
    [**set_ImportEndPoints**](#set_ImportEndPoints)
   Set the Create End Points option value.
 
    [**set_ImportKeepModelSpace**](#set_ImportKeepModelSpace)
   Set the value of the Keep Model Space option.
 
    [**set_ImportMapLayerOn2DL**](#set_ImportMapLayerOn2DL)
   Set the value of Map Layer On 2DL sheet option.
 
    [**set_ImportPaperSpacesInBackground**](#set_ImportPaperSpacesInBackground)
   Set the value of the Paper Spaces in Background option.
 
    [**set_ImportScaleDenominator**](#set_ImportScaleDenominator)
   Get the denominator value of the scale factor.
 
    [**set_ImportScaleNumerator**](#set_ImportScaleNumerator)
   Set the numerator value of the scale factor.
 
    [**set_ImportUnit**](#set_ImportUnit)
   Set the import unit.

 ## Properties   

   **Parameters:**

     oExportBlocks
   	**Legal values**:
  An available value of the enum CatDxfExportBlocksEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oExportDimension
   	**Legal values**:
	  
TRUE : Export dimensions as dimensions.
    
FALSE : Export dimensions as graphical block.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oExportLayerName
   	**Legal values**:
	  
TRUE : Export Layer Name.
    
FALSE : Export Layer Number.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oMode
   	**Legal values**:
  An available value of the enum CatDxfExportModeEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oSheets
   	**Legal values**:
  An available value of the enum CatDxfExportSheetsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oVersion
   	**Legal values**:
  An available value of the enum CatDxfExportVersionEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oViewsAsViewports
   	**Legal values**:
	  
TRUE : Export Views as Viewports enable.
    
FALSE : Export Views as Viewports disable.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oDftStandard
   	the CATBSTR corresponding to the Drafting standard.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oDimensions
   	**Legal values**:
  An available value of the enum CatDxfImportDimensionsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oDxfStandard
   	the CATBSTR corresponding to the Dxf standard.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oEndPoints
   	**Legal values**:
  An available value of the enum CatDxfImportCreateEndPointsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oKeepModelSpace
   	**Legal values**:
	  
TRUE : always keep the entire Model Space in its own sheet.
    
FALSE : keep the entire Model Space in its own sheet but only if the automatic management detects that it's required.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oMapLayerOn2DL
   	**Legal values**:
	  
TRUE : always Map Layer On 2DL sheets.
    
FALSE : No specific treatment on layer

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oPaperSpacesInBackground
   	**Legal values**:
	  
TRUE : All Paper Spaces entities are put into the corresponding Sheet's Background
    
FALSE : All Paper Spaces entities are put into a view inside the corresponding Sheet's Working Views

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oScaleDen
   	the denominator value of the scale factor.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oScaleNum
   	the numerator value of the scale factor.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oUnit
   	**Legal values**:
  An available value of the enum CatDxfImportUnitEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

 ## Methods   

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     ioAdminLevel
            
If the option is locked, AdminLevel gives the administration
       level that imposes the value of the option.
	   
If the option is not locked, AdminLevel gives the administration
       level that will give the value of the option after a reset.
 
     ioLocked
         Indicates if the option has been locked.
 
     oModified
         Indicates if the option has been explicitly modified or remain
      to the administrated value.

   **Returns:** 
    	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE:   to lock the option.
 	  
FALSE:   to unlock the option.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iExportBlocks
   	**Legal values**:
  An available value of the enum CatDxfExportBlocksEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iExportDimension
   	**Legal values**:
	  
TRUE : Export dimensions as dimensions.
    
FALSE : Export dimensions as graphical block.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iExportLayerName
   	**Legal values**:
	  
TRUE : Export Layer Name.
    
FALSE : Export Layer Number.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iMode
   	**Legal values**:
  An available value of the enum CatDxfExportModeEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iSheets
   	**Legal values**:
  An available value of the enum CatDxfExportSheetsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iVersion
   	**Legal values**:
  An available value of the enum CatDxfExportVersionEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iViewsAsViewports
   	**Legal values**:
	  
TRUE : Enable the export of views as Viewports.
    
FALSE : Disable the export of views as Viewports.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDftStandard
   	the CATBSTR corresponding to the Drafting standard.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDimensions
   	**Legal values**:
  An available value of the enum CatDxfImportDimensionsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDxfStandard
   	the CATBSTR corresponding to the Dxf standard.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iEndPoints
   	**Legal values**:
  An available value of the enum CatDxfImportCreateEndPointsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iKeepModelSpace
   	**Legal values**:
	  
TRUE : always keep the entire Model Space in its own sheet.
    
FALSE : keep the entire Model Space in its own sheet but only if the automatic management detects that it's required.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iMapLayerOn2DL
   	**Legal values**:
	  
TRUE : always Map Layer On 2DL sheets.
    
FALSE : No specific treatment on layer

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iPaperSpacesInBackground
   	**Legal values**:
	  
TRUE : All Paper Spaces entities are put into the corresponding Sheet's Background
    
FALSE : All Paper Spaces entities are put into a view inside the corresponding Sheet's Working Views

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iScaleDen
   	the denominator value of the scale factor, which is supposed to be not null.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iScaleNum
   	the numerator value of the scale factor.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iUnit
   	**Legal values**:
  An available value of the enum CatDxfImportUnitEnum

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

---
