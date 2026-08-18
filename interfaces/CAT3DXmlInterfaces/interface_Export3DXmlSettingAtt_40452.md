# Export3DXmlSettingAtt (Object)

***    Represents  a  setting  controller  for  the  3D XML  export  settings.***  

  **Role**:  This  interface  is  implemented  by  a  component  which  
  represents  the  controller  of  the  3D XML  export  settings.---

 ## Property Index
 
    [**AlternateView**](#AlternateView)

    [**Animation**](#Animation)
  Returns or sets the animation activation flag.
 
    [**AnnotatedView**](#AnnotatedView)

    [**Annotation3D**](#Annotation3D)
  Returns or sets the 3D annotation activation flag.
 
    [**DesignReview**](#DesignReview)
  Returns or sets the Design Review activation flag.
 
    [**GeometryRepresentationFormat**](#GeometryRepresentationFormat)
  Returns or sets the format of geometry representation.
 
    [**Measure**](#Measure)

    [**PPRSaveConfig**](#PPRSaveConfig)
  Returns or sets the PPR config.
 
    [**Presentation**](#Presentation)

    [**Section**](#Section)

    [**SurfaceAccuracy**](#SurfaceAccuracy)
  Returns or sets the surface accuracy.
 
    [**WorkInstructions**](#WorkInstructions)
  Returns or sets the Work Instructions activation flag.

 ## Method Index
 
    [**GetAlternateViewInfo**](#GetAlternateViewInfo)

    [**GetAnimationInfo**](#GetAnimationInfo)
   Retrieves environment informations for the animation setting.
 
    [**GetAnnotatedViewInfo**](#GetAnnotatedViewInfo)

    [**GetAnnotation3DInfo**](#GetAnnotation3DInfo)
   Retrieves environment informations for the 3D annotation setting.
 
    [**GetDesignReviewInfo**](#GetDesignReviewInfo)
   Retrieves environment informations for the Design Review setting.
 
    [**GetGeometryRepresentationFormatInfo**](#GetGeometryRepresentationFormatInfo)
   Retrieves environment informations for the geometry representation format setting.
 
    [**GetMeasureInfo**](#GetMeasureInfo)

    [**GetPPRSaveConfigInfo**](#GetPPRSaveConfigInfo)
   Retrieves environment informations for the PPRSaveConfig setting.
 
    [**GetPresentationInfo**](#GetPresentationInfo)

    [**GetSectionInfo**](#GetSectionInfo)

    [**GetSurfaceAccuracyInfo**](#GetSurfaceAccuracyInfo)
   Retrieves environment informations for the surface accuracy setting.
 
    [**GetWorkInstructionsInfo**](#GetWorkInstructionsInfo)
   Retrieves environment informations for the Work Instructions setting.
 
    [**SetAlternateViewLock**](#SetAlternateViewLock)

    [**SetAnimationLock**](#SetAnimationLock)
   Locks or unlocks the flag.
 
    [**SetAnnotatedViewLock**](#SetAnnotatedViewLock)

    [**SetAnnotation3DLock**](#SetAnnotation3DLock)
   Locks or unlocks the flag.
 
    [**SetDesignReviewLock**](#SetDesignReviewLock)
   Locks or unlocks the flag.
 
    [**SetGeometryRepresentationFormatLock**](#SetGeometryRepresentationFormatLock)
   Locks or unlocks the flag.
 
    [**SetMeasureLock**](#SetMeasureLock)

    [**SetPPRSaveConfigLock**](#SetPPRSaveConfigLock)
   Locks or unlocks the flag.
 
    [**SetPresentationLock**](#SetPresentationLock)

    [**SetSectionLock**](#SetSectionLock)

    [**SetSurfaceAccuracyLock**](#SetSurfaceAccuracyLock)
   Locks or unlocks the flag.
 
    [**SetWorkInstructionsLock**](#SetWorkInstructionsLock)
   Locks or unlocks the flag.

 ## Properties   

   **Deprecated:** 
    R19
 This method will be replaced by 
 Returns or sets the alternate view activation flag.

  **Example:**  
    
  This  example  activates  the  alternate  view  export.     


  **Example:**  
    
  This  example  activates  the  animation  export.     


   **Deprecated:** 
    R19
 This method will be replaced by 
  Returns or sets the annotated view activation flag.

  **Example:**  
    
  This  example  activates  the  annotated  view  export.     


  **Example:**  
    
  This  example  activates  the  3D annotation  export.     


  **Example:**  
    
  This  example  activates  the  Design Review  export.     


  **Example:**  
    
  This  example  sets  the  representation  format  to
  the  exact  mode.


   **Deprecated:** 
    R19
 This method will be replaced by 
 Returns or sets the measure activation flag.

  **Example:**  
    
  This  example  activates  the  measure  export.     


  **Example:**  
    
  This  example  sets  the  PPR config. Product  And  resources  
  export  is  acivated.


   **Deprecated:** 
    R19
 This method will be replaced by 
 Returns or sets the presentation activation flag.

  **Example:**  
    
  This  example  activates  the  presentation  export.     


   **Deprecated:** 
    R19
 This method will be replaced by 
 Returns or sets the section activation flag.

  **Example:**  
    
  This  example  activates  the  section  export.     


  **Example:**  
    
  This  example  sets  the  surface accuracy  used  by
  the  exact  mode.


  **Example:**  
    
  This  example  activates  the  Work Instructions  export.     


 ## Methods   

   **Deprecated:** 
    R19
 This method will be replaced by 
  Retrieves environment informations for the alternate view setting.
 **Role**:Retrieves the state of the alternate view setting in the current environment. 
 
   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
  Retrieves environment informations for the annotated view setting.
 **Role**:Retrieves the state of the annotated view setting in the current environment. 
 
   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
 Retrieves environment informations for the measure setting.
 **Role**:Retrieves the state of the measure setting in the current environment. 
 
   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
  Retrieves environment informations for the presentation setting.
 **Role**:Retrieves the state of the presentation setting in the current environment. 
 
   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
  Retrieves environment informations for the section setting.
 **Role**:Retrieves the state of the section setting in the current environment. 
 
   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     AdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     oLocked
      Indicates if the parameter has been locked. 
     oModified
    Indicates if the parameter has been explicitly modified or remain      to the administrated value.

   **Returns:** 
   	**Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
 Locks or unlocks the flag.
 **Role**:Locks or unlocks the parameter if it is 
 possible in the current administrated. In user mode this method 
 will always return E_FAIL.
 
   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
 Locks or unlocks the flag.
 **Role**:Locks or unlocks the parameter if it is 
 possible in the current administrated. In user mode this method 
 will always return E_FAIL.
 
   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
 Locks or unlocks the flag.
 **Role**:Locks or unlocks the parameter if it is 
 possible in the current administrated. In user mode this method 
 will always return E_FAIL.
 
   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
 Locks or unlocks the flag.
 **Role**:Locks or unlocks the parameter if it is 
 possible in the current administrated. In user mode this method 
 will always return E_FAIL.
 
   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Deprecated:** 
    R19
 This method will be replaced by 
 Locks or unlocks the flag.
 **Role**:Locks or unlocks the parameter if it is 
 possible in the current administrated. In user mode this method 
 will always return E_FAIL.
 
   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

   **Parameters:**

     iLocked
    The locking operation to be performed	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Returns:** 
    **Legal values**:
	  
S_OK :   on Success
 	  
E_FAIL:  on failure

---
