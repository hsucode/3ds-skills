# Ig2SettingAtt (Object)

   Interface dedicated to modify or read the current settings
 corresponding to the IG2 Data Exchange
 
 Ensure consistency with the C++ interface to which the work is delegated.  

---

 ## Property Index
 
    [**ExportMode**](#ExportMode)
   Get the Export Mode option value.
 
    [**ExportSheets**](#ExportSheets)
   Get the Exported Sheets option value.
 
    [**ImportDestinationView**](#ImportDestinationView)
   Get the destination view.
 
    [**ImportDftStandard**](#ImportDftStandard)
   Get the name of the Drafting standard, which define 
 the standard of the resulting CATDrawing file.
 
    [**ImportDimensions**](#ImportDimensions)
   Get the Import dimensions option value.
 
    [**ImportEndPoints**](#ImportEndPoints)
   Get the Create End Points option value.
 
    [**ImportUnit**](#ImportUnit)
   Get the import unit.

 ## Method Index
 
    [**GetExportModeInfo**](#GetExportModeInfo)
   Retrieves environment informations for the Export Mode option.
 
    [**GetExportSheetsInfo**](#GetExportSheetsInfo)
   Retrieves environment informations for the Exported Sheets option.
 
    [**GetImportDestinationViewInfo**](#GetImportDestinationViewInfo)
   Retrieves environment informations for the destination view option.
 
    [**GetImportDftStandardInfo**](#GetImportDftStandardInfo)
   Retrieves environment informations for the Drafting standard option.
 
    [**GetImportDimensionsInfo**](#GetImportDimensionsInfo)
   Retrieves environment informations for the Import dimensions option.
 
    [**GetImportEndPointsInfo**](#GetImportEndPointsInfo)
   Retrieves environment informations for the Create End Points option.
 
    [**GetImportUnitInfo**](#GetImportUnitInfo)
   Retrieves environment informations for the import unit option.
 
    [**SetExportModeLock**](#SetExportModeLock)
   Locks or unlocks the Export Mode option if the
 operation is allowed in the current administrated environment.
 
    [**SetExportSheetsLock**](#SetExportSheetsLock)
   Locks or unlocks the Exported Sheets option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportDestinationViewLock**](#SetImportDestinationViewLock)
   Locks or unlocks the import destination view if the
 operation is allowed in the current administrated environment.
 
    [**SetImportDftStandardLock**](#SetImportDftStandardLock)
   Locks or unlocks the Drafting standard option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportDimensionsLock**](#SetImportDimensionsLock)
   Locks or unlocks the Import dimensions option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportEndPointsLock**](#SetImportEndPointsLock)
   Locks or unlocks the Create End Points option if the
 operation is allowed in the current administrated environment.
 
    [**SetImportUnitLock**](#SetImportUnitLock)
   Locks or unlocks the import unit option if the
 operation is allowed in the current administrated environment.
 
    [**set_ExportMode**](#set_ExportMode)
   Set the Export Mode option value.
 
    [**set_ExportSheets**](#set_ExportSheets)
   set the Exported Sheets option value.
 
    [**set_ImportDestinationView**](#set_ImportDestinationView)
   Set the destination view.
 
    [**set_ImportDftStandard**](#set_ImportDftStandard)
   Set the name of the Drafting standard, which define 
 the standard of the resulting CATDrawing file.
 
    [**set_ImportDimensions**](#set_ImportDimensions)
   Set the Import dimensions option value.
 
    [**set_ImportEndPoints**](#set_ImportEndPoints)
   Set the Create End Points option value.
 
    [**set_ImportUnit**](#set_ImportUnit)
   Set the import unit.

 ## Properties   

   **Parameters:**

     oMode
   	**Legal values**:
  An available value of the enum CatIg2ExportModeEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oSheets
   	**Legal values**:
  An available value of the enum CatIg2ExportSheetsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oDestinationView
   	**Legal values**:
  An available value of the enum CatIg2ImportDestinationViewEnum.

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
  An available value of the enum CatIg2ImportDimensionsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oEndPoints
   	**Legal values**:
  An available value of the enum CatIg2ImportCreateEndPointsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     oUnit
   	**Legal values**:
  An available value of the enum CatIg2ImportUnitEnum.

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

     iMode
   	**Legal values**:
  An available value of the enum CatIg2ExportModeEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iSheets
   	**Legal values**:
  An available value of the enum CatIg2ExportSheetsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iDestinationView
   	**Legal values**:
  An available value of the enum CatIg2ImportDestinationViewEnum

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
  An available value of the enum CatIg2ImportDimensionsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iEndPoints
   	**Legal values**:
  An available value of the enum CatIg2ImportCreateEndPointsEnum.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iUnit
   	**Legal values**:
  An available value of the enum CatIg2ImportUnitEnum

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

---
