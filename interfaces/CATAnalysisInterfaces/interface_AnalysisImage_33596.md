# AnalysisImage (Object)

*** Represents the analysis image object.***  

---

 ## Property Index
 
    [**AnalysisColorMap**](#AnalysisColorMap)
  Returns the color map object associated with an analysis image.
 
    [**AnalysisImages**](#AnalysisImages)
  Returns the analysis images collection associated with an analysis image.

 ## Method Index
 
    [**ExportData**](#ExportData)
  Extracts image results.
 
    [**ExportDataInAnyUserAxis**](#ExportDataInAnyUserAxis)
  Extracts image results.
 
    [**ExportDataInGlobalAxis**](#ExportDataInGlobalAxis)
  Extracts image results.
 
    [**ExportDataInManualAxis**](#ExportDataInManualAxis)
  Extracts image results.
 
    [**ExportDataInUserAxis**](#ExportDataInUserAxis)
  Extracts image results.
 
    [**ExportDataWithMeshPartId**](#ExportDataWithMeshPartId)
  Extracts image results and location with mesh part name (as identifier).
 
    [**ResetSelection**](#ResetSelection)
  Resets all selections in an image.
 
    [**SetActivationStatus**](#SetActivationStatus)
  Activates oe deactivates an image.
 
    [**SetCurrentOccurrence**](#SetCurrentOccurrence)
  Sets occurrence number for an image.
 
    [**SetSelection**](#SetSelection)
  Adds a selection to an image.
 
    [**Update**](#Update)
  Updates an image.

 ## Properties   

 ## Methods   

   **Parameters:**

     iFolder
     The folder to store the file to create 
     iFileName
    The name of the file to create 
     iExtensionType
       The extension of the file
 **Legal values**:
 
 - "xls" for a Microsoft Excel workbook
 - "txt" for a text file.

   **Parameters:**

     iFolder
     The folder to store the file to create 
     iFileName
    The name of the file to create 
     iExtensionType
       The extension of the file
 **Legal values**:
 
 - "xls" for a Microsoft Excel workbook
 - "txt" for a text file.

     iAxisSystem
    Reference to the axis system to be used for location transformation. 
     iProduct
    Reference to the product, where the above axis system is defined.   
     iAxisOrientationType
    Coordinate system type of location axis system 
     iExportMeshPartID
    Flag for exporting with meshpartid or not

   **Parameters:**

     iFolder
     The folder to store the file to create 
     iFileName
    The name of the file to create 
     iExtensionType
       The extension of the file
 **Legal values**:
 
 - "xls" for a Microsoft Excel workbook
 - "txt" for a text file.

     iAxisOrientationType
    Coordinate system type of location axis system 
     iExportMeshPartID
    Flag for exporting with meshpartid or not

   **Parameters:**

     iFolder
     The folder to store the file to create 
     iFileName
    The name of the file to create 
     iExtensionType
       The extension of the file
 **Legal values**:
 
 - "xls" for a Microsoft Excel workbook
 - "txt" for a text file.

     iOrigin
    Origin of Location axis system 
     iXDirection
    co-ordinates of a point on X- axis of Location axis system 
     iYDirection
    co-ordinates of a point on Y- axis of Location axis system 
     iZDirection
    co-ordinates of a point on Z- axis of Location axis system 
     iAxisOrientationType
    Coordinate system type of location axis system 
     iExportMeshPartID
    Flag for exporting with meshpartid or not

   **Parameters:**

     iFolder
     The folder to store the file to create 
     iFileName
    The name of the file to create 
     iExtensionType
       The extension of the file
 **Legal values**:
 
 - "xls" for a Microsoft Excel workbook
 - "txt" for a text file.

     iAxisSystem
    Reference to the axis system to be used for location transformation. 
     iProduct
    Reference to the product, where the above axis system is defined.   
     iAxisOrientationType
    Coordinate system type of location axis system 
     iExportMeshPartID
    Flag for exporting with meshpartid or not

   **Parameters:**

     iFolder
     The folder to store the file to create 
     iFileName
    The name of the file to create 
     iExtensionType
       The extension of the file
 **Legal values**:
 
 - "xls" for a Microsoft Excel workbook
 - "txt" for a text file.

   **Parameters:**

     iActivationStatus
     To activate or not the current image.

   **Parameters:**

     iOccurrenceNumber
     The number to select **Legal value**: 1 &le; iOccurrenceNumber &le; nbOccurrence

   **Parameters:**

     iReference
     The selectionGroup to add 
     iReplaceMode
    To replace or not the current selections.
