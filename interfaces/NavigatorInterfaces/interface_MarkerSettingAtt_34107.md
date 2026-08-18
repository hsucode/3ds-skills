# MarkerSettingAtt (Object)

   Interface to handle the Marker settings

 The different settings are:

 MarkerAutoUpdate
   ** Update on product structure modifications and scenes activation.**  

 MarkerDefaultsColor

 MarkerDefaultsWeight

 MarkerDefaultsDashed

 Marker2DAutoNaming

 Marker3DAutoNaming

 MarkerTextColor2D

 MarkerTextWeight2D

 MarkerTextDashed2D

 MarkerTextDefaultsFont2D

 MarkerTextDefaultsSize2D

 MarkerTextColor3D

 MarkerTextWeight3D

 MarkerTextDashed3D

 MarkerTextDefaultsFont3D

 MarkerTextDefaultsSize3D

---

 ## Property Index
 
    [**Marker2DAutoNaming**](#Marker2DAutoNaming)
  Returns or sets the activation state for 2D annotations automatic naming (TRUE naming is automatic, FALSE the naming is not automatic).
 
    [**Marker3DAutoNaming**](#Marker3DAutoNaming)
  Returns or sets the activation state for 3D annotations automatic naming (TRUE naming is automatic, FALSE the naming is not automatic).
 
    [**MarkerDefaultsDashed**](#MarkerDefaultsDashed)
  Returns or sets the default dashed value of an annotation (oValue the dashed value).
 
    [**MarkerDefaultsWeight**](#MarkerDefaultsWeight)
  Returns or sets the default weight value of an annotation (oValue the weight value).
 
    [**MarkerTextDashed2D**](#MarkerTextDashed2D)
  Returns or sets the default dashed value of a 2D text annotation (oValue the dashed value).
 
    [**MarkerTextDashed3D**](#MarkerTextDashed3D)
  Returns or sets the default dashed value of a 3D text annotation (oValue the dashed value).
 
    [**MarkerTextDefaultsFont2D**](#MarkerTextDefaultsFont2D)
  Returns or sets the default font of a 2D annotation (oValue the font name).
 
    [**MarkerTextDefaultsFont3D**](#MarkerTextDefaultsFont3D)
  Returns or sets the default font of a 3D annotation (oValue the font name).
 
    [**MarkerTextDefaultsSize2D**](#MarkerTextDefaultsSize2D)
  Returns or sets the default size value of a 2d annotation (oValue the size value).
 
    [**MarkerTextDefaultsSize3D**](#MarkerTextDefaultsSize3D)
  Returns or sets the default size value of a 3d annotation (oValue the size value).
 
    [**MarkerTextWeight2D**](#MarkerTextWeight2D)
  Returns or sets the default weight value of a 2D text annotation (oValue the weight value).
 
    [**MarkerTextWeight3D**](#MarkerTextWeight3D)
  Returns or sets the default weight value of a 3D text annotation (oValue the weight value).

 ## Method Index
 
    [**GetMarker2DAutoNamingInfo**](#GetMarker2DAutoNamingInfo)
   Retrieves environment informations for the Marker2DAutoNaming parameter.
 
    [**GetMarker3DAutoNamingInfo**](#GetMarker3DAutoNamingInfo)
   Retrieves environment informations for the Marker3DAutoNaming parameter.
 
    [**GetMarkerDefaultsColor**](#GetMarkerDefaultsColor)
  Returns the default color of an annotation (oRed, oGreen, oBlue: RGB values of the color).
 
    [**GetMarkerDefaultsColorInfo**](#GetMarkerDefaultsColorInfo)
   Retrieves environment informations for the MarkerDefaultsColor parameter.
 
    [**GetMarkerDefaultsDashedInfo**](#GetMarkerDefaultsDashedInfo)
   Retrieves environment informations for the MarkerDefaultsDashed parameter.
 
    [**GetMarkerDefaultsWeightInfo**](#GetMarkerDefaultsWeightInfo)
   Retrieves environment informations for the MarkerDefaultsWeight parameter.
 
    [**GetMarkerTextColor2D**](#GetMarkerTextColor2D)
  Returns the default color of a 2D text annotation (oRed, oGreen, oBlue: RGB values of the color).
 
    [**GetMarkerTextColor2DInfo**](#GetMarkerTextColor2DInfo)
   Retrieves environment informations for the MarkerTextColor2D parameter.
 
    [**GetMarkerTextColor3D**](#GetMarkerTextColor3D)
  Returns the default color of a 3D text annotation (oRed, oGreen, oBlue: RGB values of the color).
 
    [**GetMarkerTextColor3DInfo**](#GetMarkerTextColor3DInfo)
   Retrieves environment informations for the MarkerTextColor3D parameter.
 
    [**GetMarkerTextDashed2DInfo**](#GetMarkerTextDashed2DInfo)
   Retrieves environment informations for the MarkerTextDashed2D parameter.
 
    [**GetMarkerTextDashed3DInfo**](#GetMarkerTextDashed3DInfo)
   Retrieves environment informations for the MarkerTextDashed3D parameter.
 
    [**GetMarkerTextDefaultsFont2DInfo**](#GetMarkerTextDefaultsFont2DInfo)
   Retrieves environment informations for the MarkerDefaultsFont2D parameter.
 
    [**GetMarkerTextDefaultsFont3DInfo**](#GetMarkerTextDefaultsFont3DInfo)
   Retrieves environment informations for the MarkerDefaultsFont3D parameter.
 
    [**GetMarkerTextDefaultsSize2DInfo**](#GetMarkerTextDefaultsSize2DInfo)
   Retrieves environment informations for the MarkerDefaultsSize2D parameter.
 
    [**GetMarkerTextDefaultsSize3DInfo**](#GetMarkerTextDefaultsSize3DInfo)
   Retrieves environment informations for the MarkerDefaultsSize3D parameter.
 
    [**GetMarkerTextWeight2DInfo**](#GetMarkerTextWeight2DInfo)
   Retrieves environment informations for the MarkerTextWeight2D parameter.
 
    [**GetMarkerTextWeight3DInfo**](#GetMarkerTextWeight3DInfo)
   Retrieves environment informations for the MarkerTextWeight3D parameter.
 
    [**SetMarker2DAutoNamingLock**](#SetMarker2DAutoNamingLock)
  Locks or unlocks the Marker2DAutoNaming parameter.
 
    [**SetMarker3DAutoNamingLock**](#SetMarker3DAutoNamingLock)
  Locks or unlocks the Marker3DAutoNaming parameter.
 
    [**SetMarkerDefaultsColor**](#SetMarkerDefaultsColor)
  Sets the default color of an annotation (iRed, iGreen, iBlue: RGB values for the desired color)
 
    [**SetMarkerDefaultsColorLock**](#SetMarkerDefaultsColorLock)
  Locks or unlocks the MarkerDefaultsColor parameter.
 
    [**SetMarkerDefaultsDashedLock**](#SetMarkerDefaultsDashedLock)
  Locks or unlocks the MarkerDefaultsDashed parameter.
 
    [**SetMarkerDefaultsWeightLock**](#SetMarkerDefaultsWeightLock)
  Locks or unlocks the MarkerDefaultsWeight parameter.
 
    [**SetMarkerTextColor2D**](#SetMarkerTextColor2D)
  Sets the default color of a 2D text annotation (iRed, iGreen, iBlue: RGB values for the desired color).
 
    [**SetMarkerTextColor2DLock**](#SetMarkerTextColor2DLock)
  Locks or unlocks the MarkerTextColor2D parameter.
 
    [**SetMarkerTextColor3D**](#SetMarkerTextColor3D)
  Sets the default color of a 3D text annotation (iRed, iGreen, iBlue: RGB values for the desired color).
 
    [**SetMarkerTextColor3DLock**](#SetMarkerTextColor3DLock)
  Locks or unlocks the MarkerTextColor3D parameter.
 
    [**SetMarkerTextDashed2DLock**](#SetMarkerTextDashed2DLock)
  Locks or unlocks the MarkerTextDashed parameter.
 
    [**SetMarkerTextDashed3DLock**](#SetMarkerTextDashed3DLock)
  Locks or unlocks the MarkerTextDashed3D parameter.
 
    [**SetMarkerTextDefaultsFont2DLock**](#SetMarkerTextDefaultsFont2DLock)
  Locks or unlocks the MarkerDefaultsFont2D parameter.
 
    [**SetMarkerTextDefaultsFont3DLock**](#SetMarkerTextDefaultsFont3DLock)
  Locks or unlocks the MarkerDefaultsFont3D parameter.
 
    [**SetMarkerTextDefaultsSize2DLock**](#SetMarkerTextDefaultsSize2DLock)
  Locks or unlocks the MarkerDefaultsSize2D parameter.
 
    [**SetMarkerTextDefaultsSize3DLock**](#SetMarkerTextDefaultsSize3DLock)
  Locks or unlocks the MarkerDefaultsSize3D parameter.
 
    [**SetMarkerTextWeight2DLock**](#SetMarkerTextWeight2DLock)
  Locks or unlocks the MarkerTextWeight2D parameter.
 
    [**SetMarkerTextWeight3DLock**](#SetMarkerTextWeight3DLock)
  Locks or unlocks the MarkerTextWeight3D parameter.

 ## Properties   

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

   **Parameters:**

     iLocked
      the locking operation to be performed
   **Legal values**:
     
TRUE :   to lock the parameter.
     
FALSE:   to unlock the parameter.

---
