# HybridShapeLoft (Object)

*** Represents the hybrid shape loft surface feature object.***  

 **Role**: To access the data of the hybrid shape loft surface feature object.
   
This data includes:
 
 - The spine
 - The tangent surfaces to the start and end sections
 - Guide curves, sections, and couplings
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeLoft object.
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 
 Use the  CATIAHybridShapeFactory to create a HybridShapeLoft object.
 
   **See also:** 

---

 ## Property Index
 
    [**AreaLaw**](#AreaLaw)
  Gets or sets the optional area law for multi-sections element definition.
 
    [**AreaLawTolerance**](#AreaLawTolerance)
  Gets or sets the tolerance applied to area law.
 
    [**BooleanOperation**](#BooleanOperation)
  Gets or sets the boolean operation for closed lofted surface.
 
    [**CanonicalDetection**](#CanonicalDetection)
  Returns or sets whether canonical surfaces of the lofted surface are detected.
 
    [**CompEndSectionTangent**](#CompEndSectionTangent)
  Returns or sets whether the tangent surface to the end section of the lofted surface is computed.
 
    [**CompStartSectionTangent**](#CompStartSectionTangent)
  Returns or sets whether the tangent surface to the start section of the lofted surface is computed.
 
    [**Context**](#Context)
  Returns or sets the context on Loft feature.
 
    [**Relimitation**](#Relimitation)
  Returns or sets the relimitation type between sections of the loft.
 
    [**SectionCoupling**](#SectionCoupling)
  Returns or sets the type of coupling between sections of the loft.
 
    [**SmoothAngleThreshold**](#SmoothAngleThreshold)
  Returns or sets the angular threshold under which discontinuities (moving frame,
 tangency net on reference surface) will be smoothed.
 
    [**SmoothAngleThresholdActivity**](#SmoothAngleThresholdActivity)
  Returns or sets whether a angular threshold is allowed or not during lofting operation in order to smooth it.
 
    [**SmoothDeviation**](#SmoothDeviation)
  Returns or sets the deviation value (length) 
 allowed during lofting operation in order to smooth it.
 
    [**SmoothDeviationActivity**](#SmoothDeviationActivity)
  Returns or sets whether a deviation is allowed or not during lofting operation in order to smooth it.

 ## Method Index
 
    [**AddGuide**](#AddGuide)
  Adds a guide curve to the lofted surface.
 
    [**AddGuideWithTangent**](#AddGuideWithTangent)
  Adds a guide curve and a tangent surface to the lofted surface.
 
    [**AddSectionToLoft**](#AddSectionToLoft)
  Retrieves a loft section.
 
    [**GetAreaLawToleranceParameter**](#GetAreaLawToleranceParameter)
  Gets the tolerance parameter applied to area law.
 
    [**GetFacesForClosing**](#GetFacesForClosing)
  Gets start and end faces if the tangent is a computed tangent surface to the 
   start section or end section, from the lofted surface.
 
    [**GetGuide**](#GetGuide)
  Gets informations about the guide at a specified position in the list  of the lofted surface.
 
    [**GetNbOfGuides**](#GetNbOfGuides)
  Returns the number of guides in the loft object.
 
    [**GetSectionFromLoft**](#GetSectionFromLoft)
  Retrieves a loft section information.
 
    [**GetSpine**](#GetSpine)
  Gets the spine of the lofted surface.
 
    [**GetStartAndEndSectionTangent**](#GetStartAndEndSectionTangent)
  Gets the start and end section tangents of the lofted surface.
 
    [**InsertCoupling**](#InsertCoupling)
  Inserts a coupling to the loft.
 
    [**InsertCouplingPoint**](#InsertCouplingPoint)
  Inserts a coupling point to a coupling of the lofted surface.
 
    [**InsertSectionToLoft**](#InsertSectionToLoft)
  Inserts a loft section.
 
    [**ModifyGuideCurve**](#ModifyGuideCurve)
  Modifies the curve of a guide from the lofted surface.
 
    [**ModifySectionCurve**](#ModifySectionCurve)
  Modifies the curve of section from the lofted surface.
 
    [**ModifySectionOrient**](#ModifySectionOrient)
  Modifies the orientation of the curve of a section from the lofted surface.
 
    [**RemoveFaceForClosing**](#RemoveFaceForClosing)
  Removes face used to close the lofted surface.
 
    [**RemoveGuide**](#RemoveGuide)
  Removes a guide curve from the lofted surface.
 
    [**RemoveGuideTangent**](#RemoveGuideTangent)
  Removes a tangent surface of a guide from the lofted surface.
 
    [**RemoveSection**](#RemoveSection)
  Removes a loft section from the lofted surface.
 
    [**RemoveSectionPoint**](#RemoveSectionPoint)
  Removes a closing point of a section from the lofted surface.
 
    [**RemoveSectionTangent**](#RemoveSectionTangent)
  Removes the tangent surface of a section from the lofted surface.
 
    [**SetEndFaceForClosing**](#SetEndFaceForClosing)
  Sets a face to the end section from the lofted surface.
 
    [**SetEndSectionTangent**](#SetEndSectionTangent)
  Sets a tangent surface to the end section from the lofted surface.
 
    [**SetSpine**](#SetSpine)
  Sets the spine to the lofted surface.
 
    [**SetStartFaceForClosing**](#SetStartFaceForClosing)
  Sets a face to the start section from the lofted surface.
 
    [**SetStartSectionTangent**](#SetStartSectionTangent)
  Sets a tangent surface to the start section from the lofted surface.

 ## Properties   

 **Example**:
 
 This example retrieves in `oContext` the context
 for the `Loft` hybrid shape feature.


 ## Methods   

   **Parameters:**

     iGuide
        The guide curve to be added  

Sub-element(s) supported (see 

 object):  
 and 
.

   **Parameters:**

     iGuide
        The guide curve to be added  

Sub-element(s) supported (see 

 object):  
 and 
.   
     iTangent
        The tangent surface to be added.
     The guide curve must be layed on the tangent  

Sub-element(s) supported (see 
 object):  
.

   **Parameters:**

     iCrv
      Reference to the curve
 
     iOri
      Orientation
 
     iPoint
       Reference to the Closing Point

   **Parameters:**

     oStartFace
         start face used to close the loft.  
   
     oEndFace
         end face used to close the loft.

   **Parameters:**

     iPos
         position of the guide in the list where the information is retrieved.
   
     oGuide
         the guide curve.
   
     oGuideTangent
         the tangent corresponding to the guide curve.

   **Parameters:**

     oSize
        Number of guides in the loft.
 
 **Example**:
 
 This example retrieves the number of guides
 in the `hybShpLoft` hybrid shape Loft.


   **Parameters:**

     iRank
      The index of the section
 
     oCrv
      The reference to the curve
 
     oOri
      The orientation value
 
     oPoint
      The reference to the point

   **Parameters:**

     oSpineType
         type of spine = 1 : User defined spine.
                    = 2 : Automatically computed spine.
   
     oSpine
         curve used as a spine, if the spine is user defined one.

   **Parameters:**

     oStartSectionTangent
         tangent surface at start section.
   
     oEndSectionTangent
         tangent surface at end section.

   **Parameters:**

     iPosition
       The position of the coupling in the list of couplings.
   If 0 is specified, the coupling is inserted at the end of the list.
   
Sub-element(s) supported (see 

 object):  
.

   **Parameters:**

     iCouplingIndex
       The index of the coupling in the list of coupling where the point wil be inserted.
 
     iPosition
       The position of the coupling point in the list of coupling points.
   If 0 is specified, the coupling point is inserted at the end of the list.
 
     iPoint
      The point to be inserted. The point must be layed on the section with the same position.
   
Sub-element(s) supported (see 

 object):  ScVertex.

   **Parameters:**

     iType
   	 iType if set to true section is added After and iType if set to false section is added Before iSectionRef
 
     iCrv
      Reference to the curve
 
     iOri
      Orientation
 
     iPoint
       Reference to the Closing Point 
 
     iSectionRef
   	iSectionRef is the section before and after which section is added.

   **Parameters:**

     iGuide
         guide curve to be replaced.
   
     iNewGuide
         new guide curve, will replace iGuide.

   **Parameters:**

     iSection
         section curve to be replaced.
   
     iNewSection
         section will replace iSection, can be a curve or a face
   
     oCurveSection
         if iSection is a face, oCurveSection is the boundary of the face.
      oCurveSection is used as section curve.
      if Part design, the face is used to close the Loft.
   
     oClosingPoint
         if iSection is a closed curve, oClosingPoint is a new closing point
      of iSection.
      if iSection is a face, oClosingPoint is a new closing point the boundary
      of iSection.
   
     oPtDiag
         Information on closing point = 0 : No closing point has been created nor retrieved. 
                                   = 1 : A closing point has been created as a vertex.
                                   = 2 : A closing point has been created as an extremum.
                                   = 3 : A closing point has been retrieved as an extremum.

   **Parameters:**

     iSection
         section curve to be modified.
   
     iOrient
         orientation of the section curve =  1 : same orientation.
                                       = -1 : inverted orientation.
                                       =  2 : ko orientation.

   **Parameters:**

     iSection
           section curve.

   **Parameters:**

     iGuide
        The guide curve to be removed  

Sub-element(s) supported (see 

 object):  
 and 
.

   **Parameters:**

     iGuide
         guide curve of the guide from which the tangent will be removed.

   **Parameters:**

     iSection
       The loft section to remove  

Sub-element(s) supported (see 

 object):  
 and 
.

   **Parameters:**

     iSection
         section curve of the section from which the point will be removed.

   **Parameters:**

     iSection
         section curve of the section from which the tangent will be removed.

   **Parameters:**

     iFace
         The face to close the loft (Part design only).
   
Sub-element(s) supported (see 

 object):  
.

   **Parameters:**

     iTangentSection
        The tangent surface to be added. The end curve section must lay on the surface.
   
Sub-element(s) supported (see 

 object):  
.

   **Parameters:**

     iSpine
        The curve to be added as a spine.
   
Sub-element(s) supported (see 

 object):  
 and 
.

   **Parameters:**

     iFace
         The face to close the loft (Part design only).
   
Sub-element(s) supported (see 

 object):  
.

   **Parameters:**

     iTangentSection
         The tangent surface to be added. The start curve section must lay on the surface.
   
Sub-element(s) supported (see 

 object):  
.

---
