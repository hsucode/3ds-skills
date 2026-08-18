# RenderingSettingAtt (Object)

***   The interface to access a CATIARenderingSettingAtt.***  

---

 ## Property Index
 
    [**EngineInterface**](#EngineInterface)
  Returns or sets the EngineInterface parameter.
 
    [**OutputHeight**](#OutputHeight)
  Returns or sets the OutputHeight parameter.
 
    [**OutputPath**](#OutputPath)
  Returns or sets the OutputPath parameter.
 
    [**OutputSizeFrom**](#OutputSizeFrom)
  Returns or sets the OutputSizeFrom parameter.
 
    [**OutputType**](#OutputType)
  Returns or sets the OutputType parameter.
 
    [**OutputWidth**](#OutputWidth)
  Returns or sets the OutputWidth parameter.
 
    [**SaveAutoIncrement**](#SaveAutoIncrement)
  Returns or sets the SaveAutoIncrement parameter.

 ## Method Index
 
    [**GetEngineInterfaceInfo**](#GetEngineInterfaceInfo)
   Retrieves environment informations for the EngineInterface parameter.
 
    [**GetOutputHeightInfo**](#GetOutputHeightInfo)
   Retrieves environment informations for the OutputHeight parameter.
 
    [**GetOutputPathInfo**](#GetOutputPathInfo)
   Retrieves environment informations for the OutputPath parameter.
 
    [**GetOutputSizeFromInfo**](#GetOutputSizeFromInfo)
   Retrieves environment informations for the OutputSizeFrom parameter.
 
    [**GetOutputTypeInfo**](#GetOutputTypeInfo)
   Retrieves environment informations for the OutputType parameter.
 
    [**GetOutputWidthInfo**](#GetOutputWidthInfo)
   Retrieves environment informations for the OutputWidth parameter.
 
    [**GetSaveAutoIncrementInfo**](#GetSaveAutoIncrementInfo)
   Retrieves environment informations for the SaveAutoIncrement parameter.
 
    [**SetEngineInterfaceLock**](#SetEngineInterfaceLock)
  Locks or unlocks the EngineInterface parameter.
 
    [**SetOutputHeightLock**](#SetOutputHeightLock)
  Locks or unlocks the OutputHeight parameter.
 
    [**SetOutputPathLock**](#SetOutputPathLock)
  Locks or unlocks the OutputPath parameter.
 
    [**SetOutputSizeFromLock**](#SetOutputSizeFromLock)
  Locks or unlocks the OutputSizeFrom parameter.
 
    [**SetOutputTypeLock**](#SetOutputTypeLock)
  Locks or unlocks the OutputType parameter.
 
    [**SetOutputWidthLock**](#SetOutputWidthLock)
  Locks or unlocks the OutputWidth parameter.
 
    [**SetSaveAutoIncrementLock**](#SetSaveAutoIncrementLock)
  Locks or unlocks the SaveAutoIncrement parameter.

 ## Properties   

   **Parameters:**

     OutputSizeFrom
   	where to get the image size for a QuickRender.
	**Legal values**:
	  
1 :   same size as viewpoint.
 	  
2 :   fixed size.
 Ensure consistency with the C++ interface to which the work is delegated.

   **Parameters:**

     OutputType
   	where to save the image after a QuickRender.
	**Legal values**:
	  
1 :   image saved to default file.
 	  
2 :   save image to specific file.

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
