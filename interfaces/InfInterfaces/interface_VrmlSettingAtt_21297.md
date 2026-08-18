# VrmlSettingAtt (Object)

***   The interface to access a CATIAVrmlSettingAtt.***  

 This interface may be used to read or modify in the CATIA\Tools\Option\General\Compatibility.... the settings values
 of the VRML sheet.---

 ## Property Index
 
    [**ExportEdges**](#ExportEdges)
  Returns or sets the ExportEdges parameter (exported Vrml files will or will not contains edge informations).
 
    [**ExportNormals**](#ExportNormals)
  Returns or sets the ExportNormals parameter (exported Vrml files will or will not contains normal informations).
 
    [**ExportTexture**](#ExportTexture)
  Returns or sets the ExportTexture parameter (exported Vrml files will or will not contains texture informations).
 
    [**ExportTextureFile**](#ExportTextureFile)
  Returns or sets the ExportTextureFile parameter (Textures will be exported in the vrml file containing the geometry
 or in external files).
 
    [**ExportTextureFormat**](#ExportTextureFormat)
  Returns or sets the ExportTextureFormat parameter.
 
    [**ExportVersion**](#ExportVersion)
  Returns or sets the ExportVersion parameter (version of exported Vrml files).
 
    [**ImportCreaseAngle**](#ImportCreaseAngle)
  Returns or sets the ImportCreaseAngle parameter.
 
    [**ImportUnit**](#ImportUnit)
  Returns or sets the ImportUnit parameter (unit of imported Vrml files).

 ## Method Index
 
    [**GetExportBackgroundColor**](#GetExportBackgroundColor)
  Returns the ExportBackgroundColor parameter (Background color of exported Vrml files).
 
    [**GetExportBackgroundColorInfo**](#GetExportBackgroundColorInfo)
  Retrieves information about the ExportBackgroundColor setting parameter.
 
    [**GetExportEdgesInfo**](#GetExportEdgesInfo)
  Retrieves information about the ExportEdges setting parameter.
 
    [**GetExportNormalsInfo**](#GetExportNormalsInfo)
  Retrieves information about the ExportNormals setting parameter.
 
    [**GetExportTextureFileInfo**](#GetExportTextureFileInfo)
  Retrieves information about the ExportTextureFile setting parameter.
 
    [**GetExportTextureFormatInfo**](#GetExportTextureFormatInfo)
  Retrieves information about the ExportTextureFormat setting parameter.
 
    [**GetExportTextureInfo**](#GetExportTextureInfo)
  Retrieves information about the ExportTexture setting parameter.
 
    [**GetExportVersionInfo**](#GetExportVersionInfo)
  Retrieves information about the ExportVersion setting parameter.
 
    [**GetImportCreaseAngleInfo**](#GetImportCreaseAngleInfo)
  Retrieves information about the ImportCreaseAngle setting parameter.
 
    [**GetImportUnitInfo**](#GetImportUnitInfo)
  Retrieves information about the ImportUnit setting parameter.
 
    [**SetExportBackgroundColor**](#SetExportBackgroundColor)
  Sets the ExportBackgroundColor parameter (Background color of exported Vrml files).
 
    [**SetExportBackgroundColorLock**](#SetExportBackgroundColorLock)
  Locks or unlocks the ExportBackgroundColor setting parameter.
 
    [**SetExportEdgesLock**](#SetExportEdgesLock)
  Locks or unlocks the ExportEdges setting parameter.
 
    [**SetExportNormalsLock**](#SetExportNormalsLock)
  Locks or unlocks the ExportNormals setting parameter.
 
    [**SetExportTextureFileLock**](#SetExportTextureFileLock)
  Locks or unlocks the ExportTextureFile setting parameter.
 
    [**SetExportTextureFormatLock**](#SetExportTextureFormatLock)
  Locks or unlocks the ExportTextureFormat setting parameter.
 
    [**SetExportTextureLock**](#SetExportTextureLock)
  Locks or unlocks the ExportTexture setting parameter.
 
    [**SetExportVersionLock**](#SetExportVersionLock)
  Locks or unlocks the ExportVersion setting parameter.
 
    [**SetImportCreaseAngleLock**](#SetImportCreaseAngleLock)
  Locks or unlocks the ImportCreaseAngle setting parameter.
 
    [**SetImportUnitLock**](#SetImportUnitLock)
  Locks or unlocks the ImportLock setting parameter.

 ## Properties   

   **Parameters:**

     oExportEdges
    - iExportEdges	Value of ExportEdges parameter.
	**Legal values**:
	  
TRUE  :   exported Vrml files will contain edge informations.
 	  
FALSE :   exported Vrml files will not contain edge informations.

   **Parameters:**

     oExportNormals
    - iExportNormals	Value of ExportNormals parameter.
	**Legal values**:
	  
TRUE  :   exported Vrml files will contain normal informations.
 	  
FALSE :   exported Vrml files will not contain normal informations.

   **Parameters:**

     oExportTexture
    - iExportTexture	Value of ExportTexture parameter.
	**Legal values**:
	  
TRUE  :   exported Vrml files will contain texture informations.
 	  
FALSE :   exported Vrml files will not contain texture informations.

   **Parameters:**

     oExportTextureFile
    - iExportTextureFile	Value of ExportTextureFile parameter.
	**Legal values**:
	  
0 :   Textures are exported in the Vrml file containing the geometry.
 	  
1 :   Texture are exported in external files.

   **Parameters:**

     oExportTextureFormat
    - iExportTextureFormat Value of ExportTextureFormat parameter.
 **Legal values**:
   
 NOT APPLICABLE

   **Parameters:**

     oExportVersion
    - iExportVersion	Value of Import Unit parameter.
	**Legal values**:
	  
1 :   VRML 1.0.
 	  
2 :   VRML 97 (VRML 2.0).

   **Parameters:**

     oImportCreaseAngle
    - iImportCreaseAngle	Value of ImportCreaseAngle parameter.
	**Legal values**:
	  
 [0,inf]

   **Parameters:**

     oImportUnit
    - iImportUnit	Value of Import Unit parameter.
	**Legal values**:
	  
0 :   Millimeter.
 	  
1 :   Centimeter.
 	  
2 :   Meter.

 ## Methods   
