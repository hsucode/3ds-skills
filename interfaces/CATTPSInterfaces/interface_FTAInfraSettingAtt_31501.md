# FTAInfraSettingAtt (Object)

*** Represents the FT&A (Functional Tolerancing & Annotation) infrastructure setting controller object.***  

 **Role**: The FT&A infrastructure setting controller object deals with the setting
 parameters displayed in:
 
 The Tolerancing property page for the Tolerancing Standard and the Leader Associativity setting parameters.
   
To access this property page:
   
    - Click the **Options** command in the **Tools** menu
    - Click + left of Mechanical Design to unfold the workbench list   
    - Click **Functional Tolerancing & Annotation**
    - Click **Tolerancing**

 The Display property page for the Grid Display, the Grid Snap Point, the Allow Distorsions,
 the Grid Primary Spacing, the Grid Secondary Step, the GridV Primary Spacing, the GridV Secondary Step,
 the Under Set Tree Visu, the Under View Tree Visu, and the Under Feature Tree Visu
 setting parameters.
   
To access this property page:
   
    - Click the **Options** command in the **Tools** menu
    - Click + left of Mechanical Design to unfold the workbench list   
    - Click **Functional Tolerancing & Annotation**
    - Click **Display**

 The Manipulators property page for the Manipulator Reference Size, the Manipulator Zoom Capability,
 and the Move After Creation,
 setting parameters.
   
To access this property page:
   
    - Click the **Options** command in the **Tools** menu
    - Click + left of Mechanical Design to unfold the workbench list   
    - Click **Functional Tolerancing & Annotation**
    - Click **Manipulators**

 The View/Annotation Plane property page for the View Associativity, the View Referential,
 the View Referential Zoomable, and the View Profile
 setting parameters.
   
To access this property page:
   
    - Click the **Options** command in the **Tools** menu
    - Click + left of Mechanical Design to unfold the workbench list   
    - Click **Functional Tolerancing & Annotation**
    - Click **View/Annotation Plane**

 The Cgr Management property page for the Save in CGR setting parameter.
   
To access this property page:
   
    - Click the **Options** command in the **Tools** menu
    - Click + left of Infrastructure to unfold the workbench list   
    - Click **Product Structure**
    - Click **Cgr Management**
   
 The Save in CGR setting parameter represents the state of the check button named:
 Save FTA 3D Annotation representation in CGR.
 
 ---

 ## Property Index
 
    [**AllowDistortions**](#AllowDistortions)
  Returns or sets the Allow Distortions setting parameter value.
 
    [**GridDisplay**](#GridDisplay)
  Returns or sets the Grid Display setting parameter value.
 
    [**GridPrimarySpacing**](#GridPrimarySpacing)
  Returns or sets the Grid Primary Spacing setting parameter value.
 
    [**GridSecondaryStep**](#GridSecondaryStep)
  Returns or sets the Grid Secondary Step setting parameter value.
 
    [**GridSnapPoint**](#GridSnapPoint)
  Returns or sets the Grid Snap Point setting parameter value.
 
    [**GridVPrimarySpacing**](#GridVPrimarySpacing)
  Returns or sets the GridV Primary Spacing setting parameter value.
 
    [**GridVSecondaryStep**](#GridVSecondaryStep)
  Returns or sets the GridV Secondary Step setting parameter value.
 
    [**LeaderAssociativity**](#LeaderAssociativity)
  Returns or sets the Leader Associativity setting parameter value.
 
    [**ManRefSiz**](#ManRefSiz)
  Returns or sets the Manipulator Reference Size setting parameter value.
 
    [**ManZooCap**](#ManZooCap)
  Returns or sets the Manipulator Zoom Capability setting parameter value.
 
    [**MoveAfterCreation**](#MoveAfterCreation)
  Returns or sets the Move After Creation setting parameter value.
 
    [**SaveInCGR**](#SaveInCGR)
  Returns or sets the Save In CGR setting parameter value.
 
    [**Standard**](#Standard)
  Returns or sets the Tolerancing Standard setting parameter value.
 
    [**UnderFeature**](#UnderFeature)
  Returns or sets the Under Geometric Feature Nodes setting parameter value.
 
    [**UnderSet**](#UnderSet)
  Returns or sets the Under Annotation Set Node setting parameter value.
 
    [**UnderView**](#UnderView)
  Returns or sets the Under View/Annotation Plane Nodes setting parameter value.
 
    [**ViewAssociativity**](#ViewAssociativity)
  Returns or sets the View Associativity setting parameter value.
 
    [**ViewProfile**](#ViewProfile)
  Returns or sets the View Profile setting parameter value.
 
    [**ViewReferential**](#ViewReferential)
  Returns or sets the View Referential setting parameter value.
 
    [**ViewReferentialZoomable**](#ViewReferentialZoomable)
  Returns or sets the View Referential Zoomable setting parameter value.

 ## Method Index
 
    [**GetAllowDistortionsInfo**](#GetAllowDistortionsInfo)
   Retrieves information about the Allow Distorsions setting parameter value.
 
    [**GetGridDisplayInfo**](#GetGridDisplayInfo)
   Retrieves information about the Grid Display setting parameter value.
 
    [**GetGridPrimarySpacingInfo**](#GetGridPrimarySpacingInfo)
   Retrieves information about the Grid Primary Spacing setting parameter value.
 
    [**GetGridSecondaryStepInfo**](#GetGridSecondaryStepInfo)
   Retrieves information about the Grid Secondary Step setting parameter value.
 
    [**GetGridSnapPointInfo**](#GetGridSnapPointInfo)
   Retrieves information about the Grid Snap Point setting parameter value.
 
    [**GetGridVPrimarySpacingInfo**](#GetGridVPrimarySpacingInfo)
   Retrieves information about the GridV Primary Spacing setting parameter value.
 
    [**GetGridVSecondaryStepInfo**](#GetGridVSecondaryStepInfo)
   Retrieves information about the GridV Secondary Step setting parameter value.
 
    [**GetLeaderAssociativityInfo**](#GetLeaderAssociativityInfo)
   Retrieves information about the Leader Associativity setting parameter value.
 
    [**GetManRefSizInfo**](#GetManRefSizInfo)
   Retrieves information about the Manipulator Reference Size setting parameter value.
 
    [**GetManZooCapInfo**](#GetManZooCapInfo)
   Retrieves information about the Manipulator Zoom Capability setting parameter value.
 
    [**GetMoveAfterCreationInfo**](#GetMoveAfterCreationInfo)
   Retrieves information about the Move After Creation setting parameter value.
 
    [**GetSaveInCGRInfo**](#GetSaveInCGRInfo)
   Retrieves information about the Save In CGR setting parameter value.
 
    [**GetStandardInfo**](#GetStandardInfo)
   Retrieves information about the Tolerancing Standard setting parameter value.
 
    [**GetUnderFeatureInfo**](#GetUnderFeatureInfo)
   Retrieves information about the Under Geometric Feature Nodes setting parameter value.
 
    [**GetUnderSetInfo**](#GetUnderSetInfo)
   Retrieves information about the Under Annotation Set Node setting parameter value.
 
    [**GetUnderViewInfo**](#GetUnderViewInfo)
   Retrieves information about the Under View/Annotation Plane Nodes setting parameter value.
 
    [**GetViewAssociativityInfo**](#GetViewAssociativityInfo)
   Retrieves information about the View Associativity setting parameter value.
 
    [**GetViewProfileInfo**](#GetViewProfileInfo)
   Retrieves information about the View Profile setting parameter value.
 
    [**GetViewReferentialInfo**](#GetViewReferentialInfo)
   Retrieves information about the View Referential setting parameter value.
 
    [**GetViewReferentialZoomableInfo**](#GetViewReferentialZoomableInfo)
   Retrieves information about the View Referential Zoomable setting parameter value.
 
    [**SetAllowDistortionsLock**](#SetAllowDistortionsLock)
   Locks or unlocks the Allow Distorsions setting parameter value.
 
    [**SetGridDisplayLock**](#SetGridDisplayLock)
   Locks or unlocks the Grid Display setting parameter value.
 
    [**SetGridPrimarySpacingLock**](#SetGridPrimarySpacingLock)
   Locks or unlocks the Grid Primary Spacing setting parameter value.
 
    [**SetGridSecondaryStepLock**](#SetGridSecondaryStepLock)
   Locks or unlocks the Grid Secondary Step setting parameter value.
 
    [**SetGridSnapPointLock**](#SetGridSnapPointLock)
   Locks or unlocks the Grid Snap Point setting parameter value.
 
    [**SetGridVPrimarySpacingLock**](#SetGridVPrimarySpacingLock)
   Locks or unlocks the GridV Primary Spacing setting parameter value.
 
    [**SetGridVSecondaryStepLock**](#SetGridVSecondaryStepLock)
   Locks or unlocks the GridV Secondary Step setting parameter value.
 
    [**SetLeaderAssociativityLock**](#SetLeaderAssociativityLock)
   Locks or unlocks the Leader Associativity setting parameter value.
 
    [**SetManRefSizLock**](#SetManRefSizLock)
   Locks or unlocks the Manipulator Reference Size setting parameter value.
 
    [**SetManZooCapLock**](#SetManZooCapLock)
   Locks or unlocks the Manipulator Zoom Capability setting parameter value.
 
    [**SetMoveAfterCreationLock**](#SetMoveAfterCreationLock)
   Locks or unlocks the Move After Creation setting parameter value.
 
    [**SetSaveInCGRLock**](#SetSaveInCGRLock)
   Locks or unlocks the Save In CGR setting parameter value.
 
    [**SetStandardLock**](#SetStandardLock)
   Locks or unlocks the Tolerancing Standard setting parameter value.
 
    [**SetUnderFeatureLock**](#SetUnderFeatureLock)
   Locks or unlocks the Under Geometric Feature Nodes setting parameter value.
 
    [**SetUnderSetLock**](#SetUnderSetLock)
   Locks or unlocks the Under Annotation Set Node setting parameter value.
 
    [**SetUnderViewLock**](#SetUnderViewLock)
   Locks or unlocks the Under View/Annotation Plane Nodes setting parameter value.
 
    [**SetViewAssociativityLock**](#SetViewAssociativityLock)
   Locks or unlocks the View Associativity setting parameter value.
 
    [**SetViewProfileLock**](#SetViewProfileLock)
   Locks or unlocks the View Profile setting parameter value.
 
    [**SetViewReferentialLock**](#SetViewReferentialLock)
   Locks or unlocks the View Referential setting parameter value.
 
    [**SetViewReferentialZoomableLock**](#SetViewReferentialZoomableLock)
   Locks or unlocks the View Referential Zoomable setting parameter value.

 ## Properties   

   **ASME**: American Society for Mechanical Engineers 
   **ASME_3D**: American Society for Mechanical Engineers 
   **ANSI**: American National Standards Institute 
   **JIS**: Japanese Industrial Standard 
   **ISO**: International Organization for Standardization 

 ## Methods   
