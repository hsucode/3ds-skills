# HybridShapeFilletBiTangent (Object)

*** Fillet Bi-Tangent feature.***  

 **Role**: Manipulation of Fillet Bi-Tangent feature
 Allows to access data of the Fillet Bi-Tangent feature created by using two
 support surfaces, their orientation, a radius, and options
 (supports trimming and fillet extremities type)
 
   **See also:** 

---

 ## Property Index
 
    [**ConicalSectionParameter**](#ConicalSectionParameter)
  Returns or Sets parameter for conical section.
 
    [**FirstElem**](#FirstElem)
  Returns or Sets the first support surface feature.
 
    [**FirstLawRelimiter**](#FirstLawRelimiter)
  Gets or sets Law first relimiter for variable shape fillet with law management.
 
    [**FirstOrientation**](#FirstOrientation)
  Returns or  Setsthe first orientation used to specify fillet center position.
 
    [**HoldCurve**](#HoldCurve)
  Returns or Sets the Hold Curve feature.
 
    [**IntegratedLaw**](#IntegratedLaw)
  Gets or sets Integrated Law to manage Variable Shape Fillet with law.
 
    [**Radius**](#Radius)
  Returns  fillet radius in a CATIALength.
 
    [**RadiusType**](#RadiusType)
  Returns or Sets fillet radius type.
 
    [**RadiusValue**](#RadiusValue)
  Returns or Sets fillet radius value.
 
    [**RibbonRelimitationMode**](#RibbonRelimitationMode)
  Returns or Sets fillet ribbon relimitation mode (or fillet extremities mode).
 
    [**SecondElem**](#SecondElem)
  Returns or sets the Second support surface feature.
 
    [**SecondLawRelimiter**](#SecondLawRelimiter)
  Gets or sets Law second relimiter for variable shape fillet with law management.
 
    [**SecondOrientation**](#SecondOrientation)
  Returns or Sets the Second orientation used to specify fillet center position.
 
    [**SectionType**](#SectionType)
  Returns or Sets fillet section type.
 
    [**Spine**](#Spine)
  Returns or Sets  the spine feature.
 
    [**SupportsTrimMode**](#SupportsTrimMode)
  Returns or Sets whether support surfaces are trimmed or not.

 ## Method Index
 
    [**AppendNewFaceToKeep**](#AppendNewFaceToKeep)
  Append a new face to keep.
 
    [**GetFaceToKeep**](#GetFaceToKeep)
  Gets the face to keep for fillet operation.
 
    [**InvertFirstOrientation**](#InvertFirstOrientation)
  Inverts first orientation used to specify fillet center position.
 
    [**InvertSecondOrientation**](#InvertSecondOrientation)
   Inverts second orientation used to specify fillet center position.
 
    [**RemoveAllFacesToKeep**](#RemoveAllFacesToKeep)
  Remove all the faces to keep.
 
    [**RemoveFaceToKeep**](#RemoveFaceToKeep)
  Remove a face to keep.

 ## Properties   

   **Parameters:**

     oILaw
           Integrated law
 This example retrieves in `HybridIntegratedLaw` the IntegratedLaw
 for the `Fillet` hybrid shape feature.


 ## Methods   

   **Parameters:**

     iFace

   **Parameters:**

     oFace
         The face to keep for fillet operation.
   
     iPos
         Position of the face to be retrieved.

   **Parameters:**

     iFace

---
