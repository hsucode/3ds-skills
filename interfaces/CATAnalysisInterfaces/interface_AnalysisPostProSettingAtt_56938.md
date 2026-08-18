# AnalysisPostProSettingAtt (Object)

***   Interface to handle the Analysis & Simulation "PostProcessingSetting".***  

---

 ## Property Index
 
    [**AutoPreviewMode**](#AutoPreviewMode)
  Returns or sets the AutoPreviewMode parameter.
 
    [**ImageTextSize**](#ImageTextSize)
  Returns or sets the ImageTextSize parameter.
 
    [**ImageTextStacking**](#ImageTextStacking)
  Returns or sets the ImageTextStacking parameter.
 
    [**ModeImageTextSize**](#ModeImageTextSize)
  Returns or sets the ModeImageTextSize parameter.
 
    [**SaveAsNewTemplateDirectory**](#SaveAsNewTemplateDirectory)
  Returns or sets the SaveAsNewTemplateDirectory parameter.

 ## Method Index
 
    [**GetAutoPreviewModeInfo**](#GetAutoPreviewModeInfo)
   Retrieves environment informations for the AutoPreviewMode parameter.
 
    [**GetImageTextSizeInfo**](#GetImageTextSizeInfo)
   Retrieves environment informations for the ImageTextSize parameter.
 
    [**GetImageTextStackingInfo**](#GetImageTextStackingInfo)
   Retrieves environment informations for the ImageTextStacking parameter.
 
    [**GetModeImageTextSizeInfo**](#GetModeImageTextSizeInfo)
   Retrieves environment informations for the ModeImageTextSize parameter.
 
    [**GetSaveAsNewTemplateDirectoryInfo**](#GetSaveAsNewTemplateDirectoryInfo)
   Retrieves environment informations for the SaveAsNewTemplateDirectory parameter.
 
    [**SetAutoPreviewModeLock**](#SetAutoPreviewModeLock)
  Locks or unlocks the AutoPreviewMode parameter.
 
    [**SetImageTextSizeLock**](#SetImageTextSizeLock)
  Locks or unlocks the ImageTextSize parameter.
 
    [**SetImageTextStackingLock**](#SetImageTextStackingLock)
  Locks or unlocks the ImageTextStacking parameter.
 
    [**SetModeImageTextSizeLock**](#SetModeImageTextSizeLock)
  Locks or unlocks the ModeImageTextSize parameter.
 
    [**SetSaveAsNewTemplateDirectoryLock**](#SetSaveAsNewTemplateDirectoryLock)
  Locks or unlocks the SaveAsNewTemplateDirectory parameter.

 ## Properties   

   **Parameters:**

     iImageTextStacking
    **Legal values**:
   
0 : Text stacking is Horizontal
   
1 : Text stacking is Vertical
 Ensure consistency with the C++ interface to which the work is delegated.

   **Parameters:**

     iModeImageTextSize
    **Legal values**:
   
TRUE : Enables the setting of image text size
   
FALSE: Disables the setting of image text size  
 Ensure consistency with the C++ interface to which the work is delegated.

 ## Methods   

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
      
If the parameter is locked, AdminLevel gives the administration
 level that imposes the value of the parameter.
   
If the parameter is not locked, AdminLevel gives the administration
 level that will give the value of the parameter after a reset.
 
     ioLocked
    Indicates if the parameter has been locked.

   **Returns:** 
     Indicates if the parameter has been explicitly modified or remain
 to the administrated value.

   **Parameters:**

     ioAdminLevel
      
If the parameter is locked, AdminLevel gives the administration
 level that imposes the value of the parameter.
   
If the parameter is not locked, AdminLevel gives the administration
 level that will give the value of the parameter after a reset.
 
     ioLocked
    Indicates if the parameter has been locked.

   **Returns:** 
     Indicates if the parameter has been explicitly modified or remain
 to the administrated value.

   **Parameters:**

     ioAdminLevel
      
If the parameter is locked, AdminLevel gives the administration
 level that imposes the value of the parameter.
   
If the parameter is not locked, AdminLevel gives the administration
 level that will give the value of the parameter after a reset.
 
     ioLocked
    Indicates if the parameter has been locked.

   **Returns:** 
     Indicates if the parameter has been explicitly modified or remain
 to the administrated value.

   **Parameters:**

     ioAdminLevel
      
If the parameter is locked, AdminLevel gives the administration
 level that imposes the value of the parameter.
   
If the parameter is not locked, AdminLevel gives the administration
 level that will give the value of the parameter after a reset.
 
     ioLocked
    Indicates if the parameter has been locked.

   **Returns:** 
     Indicates if the parameter has been explicitly modified or remain
 to the administrated value.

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
