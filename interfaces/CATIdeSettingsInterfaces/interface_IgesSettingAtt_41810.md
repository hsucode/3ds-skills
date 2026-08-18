# IgesSettingAtt (Object)

*** Represents the CATIA IGES setting controller object.***  

 **Role**: The CATIA IGES setting controller object deals with the setting
 attributes displayed in the IGES property page.
 To access this property page:
 
  - Click the **Options** command in the **Tools** menu
  - Click + left of General to unfold the workbench list   
  - Click Compatibility
  - Right scroll to display the property pages titles until you get **IGES**
  - Click **IGES**
 
 The New Elements setting controller object can be retrieved as an item of the setting controller collection
 using its name "CAACafNewEltSettingCtrl" as follows:

""---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns or sets the Angle setting parameter value.
 
    [**ApplyJoin**](#ApplyJoin)
  Returns or sets the Apply join setting parameter value.
 
    [**AuthorName**](#AuthorName)
  Returns or sets the Author Name setting parameter value.
 
    [**AuthorOrganization**](#AuthorOrganization)
  Returns or sets the Author Organization setting parameter value.
 
    [**CrvMod**](#CrvMod)
  Returns or sets the Export BSpline mode setting parameter value.
 
    [**ExportMSBO**](#ExportMSBO)
  Returns or sets the Export Solid Mode setting parameter value.
 
    [**ExportUnit**](#ExportUnit)
  Returns or sets the Export Units setting parameter value.
 
    [**ImportGroupAsSelSet**](#ImportGroupAsSelSet)
  Returns or sets the Import Selection Set mode setting parameter value.
 
    [**OnlyShow**](#OnlyShow)
  Returns or sets the Export only show setting parameter value.
 
    [**OptC2Mode**](#OptC2Mode)
  Returns or sets the Continuity Optimization Mode setting parameter value.
 
    [**OptCleanTopoMode**](#OptCleanTopoMode)
  Returns or sets the clean topo mode setting parameter value.
 
    [**OptFittingMode**](#OptFittingMode)
  Returns or sets the Fitting Mode setting parameter value.
 
    [**OptInvalidGeomMode**](#OptInvalidGeomMode)
  Returns or sets the InvalidGeom mode setting parameter value.
 
    [**OptLoop3DMode**](#OptLoop3DMode)
  Returns or sets the Force 3D Loop setting parameter value.
 
    [**PartProdMode**](#PartProdMode)
  Returns or sets the Import Product mode setting parameter value.
 
    [**RepMod**](#RepMod)
  Returns or sets the Export representation mode setting parameter value.
 
    [**ShowCompletionDialogBox**](#ShowCompletionDialogBox)
  Returns or sets the Show/No Show dialog box setting parameter value.
 
    [**TolJoin**](#TolJoin)
  Returns or sets the join tolerance setting parameter value.
 
    [**TolOptInvalidGeom**](#TolOptInvalidGeom)
  Returns or sets the InvalidGeom Tolerance setting parameter value.
 
    [**Tolerance**](#Tolerance)
  Returns or sets the tolerance ( optimize - fitting ) setting parameter value.

 ## Method Index
 
    [**GetAngleInfo**](#GetAngleInfo)
  Retrieves information about the Angle setting parameter.
 
    [**GetApplyJoinInfo**](#GetApplyJoinInfo)
  Retrieves information about the Apply Join setting parameter.
 
    [**GetAuthorNameInfo**](#GetAuthorNameInfo)
  Retrieves environment informations for the AuthorName parameter.
 
    [**GetAuthorOrganizationInfo**](#GetAuthorOrganizationInfo)
  Retrieves environment informations for the AuthorOrganization parameter.
 
    [**GetCrvModInfo**](#GetCrvModInfo)
  Retrieves information about the Export BSpline mode setting parameter.
 
    [**GetExportMSBOInfo**](#GetExportMSBOInfo)
  Retrieves information about the Export Solid Mode setting parameter.
 
    [**GetExportUnitInfo**](#GetExportUnitInfo)
  Retrieves information about the Export Units setting parameter.
 
    [**GetImportGroupAsSelSetInfo**](#GetImportGroupAsSelSetInfo)
  Retrieves information about the Import Selection Set mode setting parameter.
 
    [**GetOnlyShowInfo**](#GetOnlyShowInfo)
  Retrieves information about the Export only show setting parameter.
 
    [**GetOptC2ModeInfo**](#GetOptC2ModeInfo)
  Retrieves information about the Continuity Optimization Mode setting parameter.
 
    [**GetOptCleanTopoModeInfo**](#GetOptCleanTopoModeInfo)
  Retrieves information about the Clean Topo Mode setting parameter.
 
    [**GetOptFittingModeInfo**](#GetOptFittingModeInfo)
  Retrieves information about the Fitting Mode setting parameter.
 
    [**GetOptInvalidGeomModeInfo**](#GetOptInvalidGeomModeInfo)
  Retrieves information about the InvalidGeom mode setting parameter.
 
    [**GetOptLoop3DModeInfo**](#GetOptLoop3DModeInfo)
  Retrieves information about the Force 3D Loop setting parameter.
 
    [**GetPartProdModeInfo**](#GetPartProdModeInfo)
  Retrieves information about the Import Product mode setting parameter.
 
    [**GetRepModInfo**](#GetRepModInfo)
  Retrieves information about the Export representation mode setting parameter.
 
    [**GetShowCompletionDialogBoxInfo**](#GetShowCompletionDialogBoxInfo)
  Retrieves information about the Show/No Show dialog box setting parameter.
 
    [**GetTolJoinInfo**](#GetTolJoinInfo)
  Retrieves information about the join tolerance setting parameter.
 
    [**GetTolOptInvalidGeomInfo**](#GetTolOptInvalidGeomInfo)
  Retrieves information about the InvalidGeom Tolerance setting parameter.
 
    [**GetToleranceInfo**](#GetToleranceInfo)
  Retrieves information about the Tolerance  ( optimize - fitting ) setting parameter.
 
    [**SetAngleLock**](#SetAngleLock)
  Locks or unlocks the Angle setting parameter.
 
    [**SetApplyJoinLock**](#SetApplyJoinLock)
  Locks or unlocks the Apply Join setting parameter.
 
    [**SetAuthorNameLock**](#SetAuthorNameLock)
  Locks or unlocks the AuthorName parameter.
 
    [**SetAuthorOrganizationLock**](#SetAuthorOrganizationLock)
  Locks or unlocks the AuthorOrganization parameter.
 
    [**SetCrvModLock**](#SetCrvModLock)
  Locks or unlocks the Export BSpline mode setting parameter.
 
    [**SetExportMSBOLock**](#SetExportMSBOLock)
  Locks or unlocks the Export Solid Mode setting parameter.
 
    [**SetExportUnitLock**](#SetExportUnitLock)
  Locks or unlocks the Export Units setting parameter.
 
    [**SetImportGroupAsSelSetLock**](#SetImportGroupAsSelSetLock)
  Locks or unlocks the Import Selection Set mode setting parameter.
 
    [**SetOnlyShowLock**](#SetOnlyShowLock)
  Locks or unlocks the Export only show setting parameter.
 
    [**SetOptC2ModeLock**](#SetOptC2ModeLock)
  Locks or unlocks the Continuity Optimizationmode setting parameter.
 
    [**SetOptCleanTopoModeLock**](#SetOptCleanTopoModeLock)
  Locks or unlocks the Clean Topo Mode setting parameter.
 
    [**SetOptFittingModeLock**](#SetOptFittingModeLock)
  Locks or unlocks the Fitting Mode setting parameter.
 
    [**SetOptInvalidGeomModeLock**](#SetOptInvalidGeomModeLock)
  Locks or unlocks the InvalidGeom mode setting parameter.
 
    [**SetOptLoop3DModeLock**](#SetOptLoop3DModeLock)
  Locks or unlocks the Force 3D Loop setting parameter.
 
    [**SetPartProdModeLock**](#SetPartProdModeLock)
  Locks or unlocks the Import Product mode setting parameter.
 
    [**SetRepModLock**](#SetRepModLock)
  Locks or unlocks the Export representation mode setting parameter.
 
    [**SetShowCompletionDialogBoxLock**](#SetShowCompletionDialogBoxLock)
  Locks or unlocks the Show/No Show dialog box setting parameter.
 
    [**SetTolJoinLock**](#SetTolJoinLock)
  Locks or unlocks the join tolerance setting parameter.
 
    [**SetTolOptInvalidGeomLock**](#SetTolOptInvalidGeomLock)
  Locks or unlocks the InvalidGeom Tolerance setting parameter.
 
    [**SetToleranceLock**](#SetToleranceLock)
  Locks or unlocks the Tolerance  ( optimize - fitting ) setting parameter.

 ## Properties   

   **Parameters:**

     oAngle
    [out]   The Angle parameter value
   **Legal values**: value of angle in degree, between 0.0 and 10.0 deg.

   **Parameters:**

     oApplyJoin
    [out]   The Apply join parameter value
   **Legal values**: 1 To Apply Join on faces, 0 otherwise.

   **Parameters:**

     oAuthorName
    [out]   The Author Name parameter value
   **Legal values**: (any text).

   **Parameters:**

     oAuthorOrganization
    [out]   The Author Organization parameter value
   **Legal values**: (any text).

   **Parameters:**

     oCrvMod
    [out]   The Export BSpline mode parameter value
   **Legal values**: 0 for standard mode;
   1 for BSpline mode : all curves and surfaces will be exported as B-Spline curves and surfaces.

   **Parameters:**

     oExportMSBO
    [out]   The Export Solid Mode parameter value
   **Legal values**: 1 to export solids and shells as 186/514 IGES entities, 0 to export them as trimmed surfaces.

   **Parameters:**

     oExportUnit
    [out]   The Export Units parameter value
   **Legal values**: 0-10 :
    0 : user unit;
    1 : Inches;
    2 : Millimeters;
    3 : Feet;
    4 : Miles;
    5 : Meters;
    6 : Kilometers;
    7 : Mils;
    8 : Microns;
    9 : Centimeters;
   10 : Microinches.

   **Parameters:**

     oImportGroupAsSelSet
    [out]   The Import Selection Set mode parameter value
   **Legal values**: 1 To map IGES Groups as Selection Sets, 0 otherwise.

   **Parameters:**

     oOnlyShow
    [out]   The Export only show parameter value
   **Legal values**: 1 to export only visible elements, 0 to export visible and invisible elements.

   **Parameters:**

     oOptC2Mode
    [out]   The Continuity Optimization Mode parameter value
   **Legal values**: 0 to Disable Optimize Continuity ;
                            1 to Enable default Optimize Continuity
                            2 to Enable Advanced Optimize Continuity.

   **Parameters:**

     oOptCleanTopoMode
    [out]   The clean topo mode parameter value
   **Legal values**: 0 to Disable the clean topo Mode, 1 to Enable the clean topo Mode.

   **Parameters:**

     oOptFittingMode
    [out]   The Fitting Mode parameter value
   **Fitting Mode values**: 0 to Disable the Fitting Mode, 1 to Enable the Fitting Mode.

   **Parameters:**

     oOptInvalidGeomMode
    [out]   The InvalidGeom mode parameter value
   **Legal values**: 0 to disable Invalid Geometry Checks, 1 to enable it.

   **Parameters:**

     oOptLoop3DMode
    [out]   The Force 3D Loop parameter value
   **Legal values**: 0 to keep file preference, 1 to Force the use of 3D representation.

   **Parameters:**

     oPartProdMode
    [out]   The Import Product mode parameter value
   **Legal values**: 0 to import 308/408 in a CATPart, 1 to create a Product Structure.

   **Parameters:**

     oRepMod
    [out]   The Export representation mode parameter value
   **Legal values**: 1 to export surfaces as wireframes, 0 otherwise.

   **Parameters:**

     oTolJoin
    [out]   The join tolerance parameter value
   **Legal values**: Value of tolerance in mm, between 0.0 and 0.1 mm.

   **Parameters:**

     oTolOptInvalidGeom
    [out]   The InvalidGeom Tolerance parameter value
   **Legal values**: value of tolerance, in mm, between 0.5 and 20 mm.

   **Parameters:**

     oTolerance
    [out]   The tolerance ( optimize - fitting ) parameter value
   **Legal values**: value of tolerance in mm, between 0.0005 and 0.10 mm.

 ## Methods   
