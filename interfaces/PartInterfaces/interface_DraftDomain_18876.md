# DraftDomain (Object)

*** Represents the draft domain.***  

 A draft domain is a basic object used by a draft shape.
 It contains objects such as an angle, a pulling direction,
 and a collection of faces to be drafted.---

 ## Property Index
 
    [**DraftAngle**](#DraftAngle)
  Returns the draft angle.
 
    [**FacesToDraft**](#FacesToDraft)
  Returns the faces to be drafted.
 
    [**MultiselectionMode**](#MultiselectionMode)
   Changes the multiselection mode.
 
    [**NeutralElement**](#NeutralElement)
  Returns or sets the draft neutral element.
 
    [**NeutralPropagationMode**](#NeutralPropagationMode)
  Returns or sets the neutral element propagation mode.
 
    [**PullingDirectionElement**](#PullingDirectionElement)
  Returns or sets the draft pulling direction element.

 ## Method Index
 
    [**AddFaceToDraft**](#AddFaceToDraft)
  Adds a face to those to be drafted.
 
    [**GetPullingDirection**](#GetPullingDirection)
  Returns the draft pulling direction.
 
    [**RemoveFaceToDraft**](#RemoveFaceToDraft)
   Removes a face from those to be drafted.
 
    [**SetPullingDirection**](#SetPullingDirection)
  Sets the draft pulling direction.
 
    [**SetVolumeSupport**](#SetVolumeSupport)
   Value the support of draft.

 ## Properties   

 **Example:**
 The following example returns in angle
 the draft angle of the draft domain firstDraftDomain:


 **Example:**
 The following example returns the collection of faces to be drafted
 of the draft domain firstDraftDomain in list:


   **Parameters:**

     iMultiselectionMode.
    The elements to be drafted can be selected explicitly (CATNoneDraftMultiselectionMode)
 or can implicitly selected as neighbors of the neutral face (CATMultiselectionByNeutralMode)

 **Example:**
 The following example returns in MultiselMode
 the multiselection mode of the
 draft domain firstDraftDomain, and then sets it to
 CATMultiselectionByNeutralMode 


 **Example:**
 The following example returns in neutral
 the neutral element of the draft domain firstDraftDomain,
 and then sets it to newNeutral:


 **Example:**
 The following example returns in propMode
 the neutral propagation mode of the
 draft domain firstDraftDomain, and then sets it to
 CATSmoothDraftNeutralPropagationMode so that
 the neutral propagation will now be smooth:


 **Example:**
 The following example returns in pullingdirection
 the pulling direction element of the draft domain firstDraftDomain,
 and then sets it to newPullingDirection:


 ## Methods   

   **Parameters:**

     iFace
      The face to add to those to be drafted  

 The following 

 object is supported:  ScFace.

 **Example:**
 The following example adds the face NewFaceToDraft
 to the draft domain CurrentDraftDomain:


 **Example:**
 The following example returns in PullDir
 the pulling direction vector components of the
 draft domain firstDraftDomain:


   **Parameters:**

     iFace
      The face to be removed from those to be drafted  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example removes the face FaceToRemove
 from the draft domain CurrentDraftDomain:


   **Parameters:**

     iX,iY,iZ
      The X, Y, and Z pulling direction vector components

 **Example:**
 The following example sets the draft pulling direction of
 the draft domain firstDraftDomain to the direction
 with the vector components 10, -5, 10:


   **Parameters:**

     iVolumeSupport

---
