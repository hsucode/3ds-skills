# Capture (Object)

*** The interface to access a CATIACapture***  

---

 ## Property Index
 
    [**ActiveView**](#ActiveView)
  Retrieves the active view for the capture.
 
    [**ActiveViewState**](#ActiveViewState)
  Retrieves the Active View state, saved or Not.
 
    [**Annotations**](#Annotations)
  Retrieves the TPSs that are visualy managed by this Capture.
 
    [**Camera**](#Camera)
  Retrieves or sets a camera.
 
    [**ClippingPlane**](#ClippingPlane)
  Retrieves the clipping plane state, activated or Not.
 
    [**Current**](#Current)
  Retrieves the Capture state, current or Not.
 
    [**ManageHideShowBody**](#ManageHideShowBody)
  Manages the visibility of Part instances, bodies and geometrical sets 
 across the Capture.
 
    [**Set**](#Set)
  Retrieves tolerancing set the Capture belongs too.
 
    [**TPSViews**](#TPSViews)
  Retrieves the TPS Views that are visualy managed by this Capture.
 
    [**ViewPoint**](#ViewPoint)
  Retrieves the ViewPoint state, saved or Not.

 ## Method Index
 
    [**DisplayCapture**](#DisplayCapture)
  Displays the Capture.
 
    [**DisplayCapture2**](#DisplayCapture2)
  Displays the Capture with mirroring annotations management.
 
    [**TPSParallelOnScreen**](#TPSParallelOnScreen)
  Gets the annotation on TPSParallelOnScreen interface.

 ## Properties   

   **Parameters:**

     oClipPlane
        The clipping plane state.

   **Parameters:**

     oCurrentState
        Capture state. if TRUE the capture is current.that means that after
     the creation of the capture, the future TPSs that would be added to 
     the document will belong to the capture.

   **Parameters:**

     obManageHideShowBody
       TRUE: If Hide/Show of these elements will be managed
    FALSE: If Hide/Show of these elements will not be managed

 ## Methods   

   **Parameters:**

     out
    boolean ibApplyMirror [out] Annotations mirroring management:
    TRUE: The annotations mirroring is activated.
    FALSE: The annotations mirroring is desactivated.
