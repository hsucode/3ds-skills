# DMUTolSettingAtt (Object)

*** Represents the DMU Tolerancing setting controller object.***  

 **Role**: The DMU Tolerancing setting controller object deals with the setting
 parameters displayed in:
 
 The DMU Tolerancing property page for the Related Surface Color and 
 the Design Mode setting parameters.
   
To access this property page:
   
    - Click the **Options** command in the **Tools** menu
    - Click + left of Digital Mockup to unfold the workbench list   
    - Click DMU Tolerancing Review

 The Cgr Management property page for the Save in CGR setting parameter.
   
To access this property page:
   
    - Click the **Options** command in the **Tools** menu
    - Click + left of Infrastructure to unfold the workbench list   
    - Click Product Structure
    - Click the Cgr Management property page
   
 The Save in CGR setting parameter represents the state of the check button named:
 Save FTA 3D Annotation representation in CGR.
 
 ---

 ## Property Index
 
    [**DesignMode**](#DesignMode)
  Returns or sets the Design Mode setting parameter value.
 
    [**PrevArea**](#PrevArea)
  Returns or sets the Preview Area setting parameter value.
 
    [**SaveCGR**](#SaveCGR)
  Returns or sets the Save in CGR setting parameter value.
 
    [**SectPattern**](#SectPattern)
  Returns or sets the Pattern of Visu setting parameter value.

 ## Method Index
 
    [**GetDesignModeInfo**](#GetDesignModeInfo)
  Retrieves informations about the Design Mode setting parameter value.
 
    [**GetPrevAreaInfo**](#GetPrevAreaInfo)
   Retrieves informations about the Preview Area setting parameter value.
 
    [**GetRelatedColors**](#GetRelatedColors)
  Retrieves the Related Surface Color setting parameter value.
 
    [**GetRelatedColorsInfo**](#GetRelatedColorsInfo)
   Retrieves informations about the Related Surface Color setting parameter value.
 
    [**GetSaveCGRInfo**](#GetSaveCGRInfo)
   Retrieves informations about the Save in CGR setting parameter value.
 
    [**GetSectPatternInfo**](#GetSectPatternInfo)
   Retrieves informations about the Pattern of Visu setting parameter value.
 
    [**SetDesignModeLock**](#SetDesignModeLock)
   Locks or unlocks the Design Mode setting parameter value.
 
    [**SetPrevAreaLock**](#SetPrevAreaLock)
   Locks or unlocks the Preview Area setting parameter value.
 
    [**SetRelatedColors**](#SetRelatedColors)
  Sets the Related Surface Color setting parameter value.
 
    [**SetRelatedColorsLock**](#SetRelatedColorsLock)
   Locks or unlocks the Related Surface Color setting parameter value.
 
    [**SetSaveCGRLock**](#SetSaveCGRLock)
   Locks or unlocks the Save in CGR setting parameter value.
 
    [**SetSectPatternLock**](#SetSectPatternLock)
   Locks or unlocks the Pattern of Visu setting parameter value.

 ## Properties   

 ## Methods   

   **Parameters:**

     oRelatedR
    [out]   The Related Surface Color red index
 
     oRelatedG
    [out]   The Related Surface Color green index
 
     oRelatedB
    [out]   The Related Surface Color blue index

   **Parameters:**

     iRelatedR
    [in]   The Related Surface Color red index
 
     iRelatedG
    [in]   The Related Surface Color green index
 
     iRelatedB
    [in]   The Related Surface Color blue index
