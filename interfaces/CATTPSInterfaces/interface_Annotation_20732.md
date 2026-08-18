# Annotation (Object)

*** Interface for the Technological Product Specification (TPS) objects.***  

 Leaf entity in the Design Pattern Composite.
 TPS modeler enables definition of specification related to surfaces.---

 ## Property Index
 
    [**SuperType**](#SuperType)
  Get the Super Type.
 
    [**TPSStatus**](#TPSStatus)
  Get the TPS Status.
 
    [**Type**](#Type)
  Get the Type.
 
    [**Z**](#Z)
  method get_Z will never be exposed

 Set the offset of the annotation

 ## Method Index
 
    [**AddLeader**](#AddLeader)
  Add a leader.
 
    [**ApplyReferencedGeomColor**](#ApplyReferencedGeomColor)
  Apply a color to referenced geometry.
 
    [**ApplyReferencedInitColor**](#ApplyReferencedInitColor)
  Apply the initial color to referenced geometry.
 
    [**AssociatedRefFrame**](#AssociatedRefFrame)
  Get the annotation on the AssociatedRefFrame interface.
 
    [**CompositeTolerance**](#CompositeTolerance)
  Get the annotation on the CompositeTolerance interface.
 
    [**ControledRadius**](#ControledRadius)
  Get the annotation on the ControledRadius interface.
 
    [**DatumSimple**](#DatumSimple)
  Get the annotation on the DatumSimple interface.
 
    [**DatumTarget**](#DatumTarget)
  Get the annotation on the DatumTarget interface.
 
    [**DefaultAnnotation**](#DefaultAnnotation)
  Get the annotation on the DefaultAnnotation interface.
 
    [**Dimension3D**](#Dimension3D)
  Get the 3D Dimension on the 3D Dimension interface.
 
    [**DimensionLimit**](#DimensionLimit)
  Get the annotation on the DimensionLimit interface.
 
    [**DimensionPattern**](#DimensionPattern)
  Get the annotation on the DimensionPattern interface.
 
    [**EnvelopCondition**](#EnvelopCondition)
  Get the annotation on the EnvelopCondition interface.
 
    [**FlagNote**](#FlagNote)
  Get the annotation on the FlagNote interface.
 
    [**FreeState**](#FreeState)
  Get the annotation on the FreeState interface.
 
    [**GetSurfaces**](#GetSurfaces)
  Get the geometry on which the Annotation is applied to.
 
    [**GetSurfacesCount**](#GetSurfacesCount)
  Count the geometry on which the Annotation is applied to.
 
    [**HasAControledRadius**](#HasAControledRadius)
  To know if the Annotation has a Controled Radius.
 
    [**HasAFreeState**](#HasAFreeState)
  To know if the Annotation has a Free State.
 
    [**HasAMaterialCondition**](#HasAMaterialCondition)
  To know if the Annotation has a Material Condition.
 
    [**HasAParticularTolElem**](#HasAParticularTolElem)
  To know if the Annotation has a Particuler Element.
 
    [**HasATolerancePerUnitBasisRestrictiveValue**](#HasATolerancePerUnitBasisRestrictiveValue)
  To know if the Annotation has a Tolerance Per Unit Basis Restricted Value.
 
    [**HasAnEnvelopCondition**](#HasAnEnvelopCondition)
  To know if the Annotation has an Envelop Condition.
 
    [**HasDimensionLimit**](#HasDimensionLimit)
  To know if the Annotation has a Dimension Limit.
 
    [**IsACompositeTolerance**](#IsACompositeTolerance)
  To know if the Annotation is a composite Tolerance.
 
    [**IsADefaultAnnotation**](#IsADefaultAnnotation)
  To know if the Annotation is a Default Annotation.
 
    [**IsADimensionPattern**](#IsADimensionPattern)
  To know if the Annotation is a Dimension Pattern.
 
    [**IsAProjectedToleranceZone**](#IsAProjectedToleranceZone)
  To know if the Annotation is a Projected Zone.
 
    [**IsAShiftedProfileTolerance**](#IsAShiftedProfileTolerance)
  To know if the Annotation is a Shifted Profile Tolerance.
 
    [**IsATangentPlane**](#IsATangentPlane)
  To know if the Annotation is a Tangent Plane.
 
    [**IsAToleranceUnitBasisValue**](#IsAToleranceUnitBasisValue)
  To know if the Annotation is a Tolerance Unit Basis Value.
 
    [**IsAToleranceZone**](#IsAToleranceZone)
  Is the a Tolerance Zone.
 
    [**IsAnAssociatedRefFrame**](#IsAnAssociatedRefFrame)
  To know if the Annotation is an Associated Reference Frame.
 
    [**MaterialCondition**](#MaterialCondition)
  Get the annotation on the MaterialCondition interface.
 
    [**ModifyVisu**](#ModifyVisu)
  To refresh the 3D visualization.
 
    [**Noa**](#Noa)
  Get the annotation on the Noa interface.
 
    [**ParticularTolElem**](#ParticularTolElem)
  Get the annotation on the ParticularTolElem interface.
 
    [**ProjectedToleranceZone**](#ProjectedToleranceZone)
  Get the annotation on the ProjectedToleranceZone interface.
 
    [**ReferenceFrame**](#ReferenceFrame)
  Get the annotation on the ReferenceFrame interface.
 
    [**Roughness**](#Roughness)
  Get the annotation on the Roughness interface.
 
    [**SetXY**](#SetXY)
  method GetXY will never be exposed

 Set TPS coordinates in the view

    [**ShiftedProfileTolerance**](#ShiftedProfileTolerance)
  Get the annotation on the ShiftedProfileTolerance interface.
 
    [**TangentPlane**](#TangentPlane)
  Get the annotation on the TangentPlane interface.
 
    [**Text**](#Text)
  Get the annotation on the Text interface.
 
    [**TolerancePerUnitBasisRestrictiveValue**](#TolerancePerUnitBasisRestrictiveValue)
  Get the annotation on the TolerancePerUnitBasisRestrictiveValue interface.
 
    [**ToleranceUnitBasisValue**](#ToleranceUnitBasisValue)
  Get the annotation on the ToleranceUnitBasisValue interface.
 
    [**ToleranceZone**](#ToleranceZone)
  Get the annotation on the ToleranceZone interface.
 
    [**TransfertToView**](#TransfertToView)
  Move the annotation in another view.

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

---
