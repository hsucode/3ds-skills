# Annotation2 (Object)

*** Interface for the Technological Product Specification (TPS) objects.***  

 Leaf entity in the Design Pattern Composite.
 TPS modeler enables definition of specification related to surfaces.---

 ## Property Index
 
    [**SuperType**](#SuperType)
  Gets the Super Type.
 
    [**TPSStatus**](#TPSStatus)
  Gets the TPS Status.
 
    [**Type**](#Type)
  Gets the Type.
 
    [**Z**](#Z)
  method get_Z will never be exposed

 Set the offset of the annotation

 ## Method Index
 
    [**AddLeader**](#AddLeader)
  Add a leader.
 
    [**DatumSimple**](#DatumSimple)
  Gets the annotation on the DatumSimple interface.
 
    [**DatumTarget**](#DatumTarget)
  Gets the annotation on the DatumTarget interface.
 
    [**DefaultAnnotation**](#DefaultAnnotation)
  Gets the annotation on the DefaultAnnotation interface.
 
    [**Dimension3D**](#Dimension3D)
  Gets the 3D Dimension on the 3D Dimension interface.
 
    [**FlagNote**](#FlagNote)
  Gets the annotation on the FlagNote interface.
 
    [**GetSurfaces**](#GetSurfaces)
  Gets the geometry on which the Annotation is applied to.
 
    [**GetSurfacesCount**](#GetSurfacesCount)
  Counts the geometry on which the Annotation is applied to.
 
    [**HasAVisualizationDimension**](#HasAVisualizationDimension)
  Checks if the Annotation uses a visualization dimension for its attachment to the geometry.
 
    [**IsADefaultAnnotation**](#IsADefaultAnnotation)
  To know if the Annotation is a Default Annotation.
 
    [**ModifyVisu**](#ModifyVisu)
  To refresh the 3D visualization.
 
    [**Noa**](#Noa)
  Gets the annotation on the Noa interface.
 
    [**NonSemanticDatum**](#NonSemanticDatum)
  Gets the annotation on the DatumSimple interface.
 
    [**NonSemanticDatumTarget**](#NonSemanticDatumTarget)
  Gets the annotation on the DatumSimple interface.
 
    [**NonSemanticDimension**](#NonSemanticDimension)
  Gets the annotation on the DatumSimple interface.
 
    [**NonSemanticGDT**](#NonSemanticGDT)
  Gets the annotation on the DatumSimple interface.
 
    [**ReferenceFrame**](#ReferenceFrame)
  Gets the annotation on the ReferenceFrame interface.
 
    [**Roughness**](#Roughness)
  Gets the annotation on the Roughness interface.
 
    [**SemanticGDT**](#SemanticGDT)
  Gets the annotation on the DatumSimple interface.
 
    [**SetXY**](#SetXY)
  method GetXY will never be exposed

 Set TPS coordinates in the view

    [**Text**](#Text)
  Gets the annotation on the Text interface.
 
    [**TransfertToView**](#TransfertToView)
  Move the annotation in another view.
 
    [**VisualizationDimension**](#VisualizationDimension)
  Gets the dimension visualization associated with the annotation.
 
    [**Weld**](#Weld)
  Gets the annotation on the Weld interface.

 ## Properties   

   **Parameters:**

     oSuperType
      The Super Type.

 The list of SuperType available:
  "FTA_NonSemantic"
  "FTA_Form"
  "FTA_Dimension"
  "FTA_Position"
  "FTA_Datum"
  "FTA_Orientation"
  "FTA_RunOut"

   **Parameters:**

     oStatus
      The Status.

   **Parameters:**

     oType
      The Type.

 List of types available ordered by SuperType:
 SuperType = "FTA_NonSemantic"
  Type = "FTA_Text"
  Type = "FTA_FlagNote"
  Type = "FTA_Roughness"
  Type = "FTA_Weld"
  Type = "FTA_Noa"
  Type = "FTA_NonSemanticDatum"
  Type = "FTA_NonSemanticTarget"
  Type = "FTA_NonSemanticGDT"
  Type = "FTA_NonSemanticDimension"

 SuperType = "FTA_Form"
  Type = "FTA_Flatness"
  Type = "FTA_Straightness"
  Type = "FTA_Circularity"
  Type = "FTA_Cylindricity"
  Type = "FTA_ProfileOfAnyLine"
  Type = "FTA_ProfileOfASurface"
  Type = "FTA_PatternTruePos"

 SuperType = "FTA_Dimension"
  Type = "FTA_LinearDimension"
  Type = "FTA_AngularDimension"
  Type = "FTA_SecondLinearDimension"
  Type = "FTA_ChamferDimension"
  Type = "FTA_BasicDimension"

 SuperType = "FTA_Position"
  Type = "FTA_TruePosition"
  Type = "FTA_Concentricity"
  Type = "FTA_Symmetry"
  Type = "FTA_PositionOfAnyLine"
  Type = "FTA_PositionOfASurface"

 SuperType = "FTA_Datum"
  Type = "FTA_DatumSimple"
  Type = "FTA_DatumTarget"
  Type = "FTA_DatumSystem"
  Type = "FTA_ReferenceFrame"

 SuperType = "FTA_Orientation"
  Type = "FTA_Parallelism"
  Type = "FTA_Perpendicularity"
  Type = "FTA_Angularity"

 SuperType = "FTA_RunOut"
  Type = "FTA_TotalRunOut"
  Type = "FTA_CircularRunOut"

   **Parameters:**

     iZ
      The offset.

 ## Methods   

   **Parameters:**

     oDim
      The 3D Dimension.

   **Parameters:**

     oFlagNote
      The annotation Flag Note.

   **Parameters:**

     oX
      The X coordinate.
 
     oY
      The Y coordinate.

   **Parameters:**

     oText
      The annotation Text.

   **Parameters:**

     iView
      The destination view.

   **Parameters:**

     oDim
      The visualization Dimension oDim employed by the annotation to display its link to the geometry.
