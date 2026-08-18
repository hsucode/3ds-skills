# AnnotationFactory2 (Object)

*** Interface for the TPS Factory.***  

 This factory is implemented on the Set 
 object. All the created specifications are added to the Set from which this 
 interface is retrieved.---

 ## Method Index
 
    [**CreateDatum**](#CreateDatum)
  Create a Datum Feature.
 
    [**CreateDatumReferenceFrame**](#CreateDatumReferenceFrame)
  Create a Reference Frame (DRF).
 
    [**CreateDatumTarget**](#CreateDatumTarget)
  Create a Datum Target.
 
    [**CreateDittoNOA**](#CreateDittoNOA)
  Create a "Ditto" NOA 

    [**CreateEvoluateDatum**](#CreateEvoluateDatum)
  Create a Datum Feature.
 
    [**CreateEvoluateText**](#CreateEvoluateText)
  Create a Text.
 
    [**CreateFlagNote**](#CreateFlagNote)
  Create a FlagNote.
 
    [**CreateNonSemanticDimension**](#CreateNonSemanticDimension)
  Creates a non semantic Dimension specification.
 
    [**CreateRoughness**](#CreateRoughness)
  Create a Roughness.
 
    [**CreateSemanticDimension**](#CreateSemanticDimension)
  Creates a semantic Dimension specification.
 
    [**CreateText**](#CreateText)
  Create a Text.
 
    [**CreateTextNOA**](#CreateTextNOA)
  Create a "Text" NOA 

    [**CreateTextNoteObjectAttribute**](#CreateTextNoteObjectAttribute)
  Create a "Text" NOA 

    [**CreateTextOnAnnot**](#CreateTextOnAnnot)
  Create a Text grouped to an annotation.
 
    [**CreateToleranceWithDRF**](#CreateToleranceWithDRF)
  Create a Tolerance With a Reference Frame DRF.
 
    [**CreateToleranceWithoutDRF**](#CreateToleranceWithoutDRF)
  Create a Tolerance Without a Reference Frame (DRF).
 
    [**CreateWeld**](#CreateWeld)
  Create a Weld 

    [**InstanciateNOA**](#InstanciateNOA)
  Instanciate an NOA from a Reference NOA.

 ## Methods   

   **Parameters:**

     iSurf
         User surface needed to construct the Datum Feature.
   
     oDatum
         The new created Datum Feature.

   **Parameters:**

     iSurf
         User surface needed to construct the Datum Target.
   
     iDatum
         Datume Feature that is in relatino with the Datum Target.
   
     oDatum
         The new created Datum Target.

   **Parameters:**

     iSurf
         The user surface on which you apply the created NOA.
   
     iNOAType
         Type of the created NOA; this string defines the Type of Noa.
      This type can be filtered using the Filter command.
   
     iDitto
         The drawing component selected to provide NOA display.
   
     iStickToGeometryOption
         This flag is TRUE to tell the factory that Stick Ditto perpendicularly to geometry option is selected.
      In this case, the ditto is instantiated without frame or leader and its origin point is stuck and set on the selected geometry.
      In addition, the default anchor point position is the middle center.
      This argument is to be set to FALSE if leader attachment to point out geometry is expected.
   
     oNoa
         The new created NOA.

   **Parameters:**

     iSurf
         User surface needed to construct the Datum Feature.
   
     iX
         X coordinate.
   
     iY
         Y coordinate.
   
     iZ
         Z coordinate.
   
     iWithLeader
         Create or not a leader on the annotation.
      If the leader is requested: The activated TPSView shall not be parallel to the surface pointed by the annotation Datum.
      If the activated TPSView is parallel to the surface pointed:
                    - The leader will be disconnected
                    - The extremity of the leader will be positioned at the origin of the part
                    - The annotation Datum is created but its status will be KO.
   
     oDatum
         The new created Datum Feature.

   **Parameters:**

     iSurf
         User surface needed to construct the Text.
   
     iX
         X coordinate.
   
     iY
         Y coordinate.
   
     iZ
         Z coordinate.
   
     iWithLeader
         Create or not a leader on the annotation.
      If the leader is requested: The activated TPSView shall not be parallel to the surface pointed by the annotation Text.
      If the activated TPSView is parallel to the surface pointed:
                    - The leader will be disconnected
                    - The extremity of the leader will be positioned at the origin of the part
                    - The annotation Text is created but its status will be KO.
   
     oText
         The new created Text.

   **Parameters:**

     iSurf
         User surface needed to construct the Flag Note.
   
     oFlagNote
         The new created Flag Note.

   **Parameters:**

     iSurf
         User surface needed to construct the Dimension.
  
     iSubType
    : 1 CATTPSDiameterDimension                    2 CATTPSRadiusDimension
  
     iType
    : 1 Linear Dimension                 2 Angular Dimension
                 3 Second Linear Dim (Small diameter/radius for torus)
   
     oDimension
         The new created Dimension.

   **Parameters:**

     iSurf
         User surface needed to construct the Roughness.
   
     oRoughness
         The new created Roughness.

   **Parameters:**

     oDimension
         The new created Dimension.

   **Parameters:**

     iSurf
         User surface needed to construct the Text.
   
     oText
         The new created Text.

   **Parameters:**

     iSurf
         The user surface on which you apply the created NOA.
   
     oNoa
         The new created NOA.

   **Parameters:**

     iSurf
         The user surface on which you apply the created NOA.
   
     iNOAType
         Type of the created NOA; this string defines the Type of Noa.
      This type can be filtered using the Filter command.
   
     oNoa
         The new created NOA.

   **Parameters:**

     iText
         Character string that makes up the text.
   
     iAnnot
         Annotation reference needed to group the Text.
   
     oText
         The new created Text.

   **Parameters:**

     iSurf
         The user surface on which you apply the new Weld.
   
     oWeld
         The new created Weld Feature.

   **Parameters:**

     iNOA
         Reference NOA.
   
     iSurf
         User surface needed to construct the Dimension.
   
     oNOA
         The new instanciated NOA.

---
