# AnnotatedView (Object)

***   Represents an annotated view.***  

---

 ## Property Index
 
    [**BehaviorMode**](#BehaviorMode)
  Returns or sets the behavior mode of the annotated view.
 
    [**Comment**](#Comment)
  Returns or sets the comment associated with the annotated view.
 
    [**FieldOfView**](#FieldOfView)
  Returns the field of view associated with the annotated view.
 
    [**Marker2Ds**](#Marker2Ds)
  Returns the Marker2D Collection associated with the annotated view.
 
    [**ProjectionMode**](#ProjectionMode)
  Returns the projection mode of the annotated view.
 
    [**Sound**](#Sound)
  Returns or sets the path of the sound file associated with the annotated view.
 
    [**Zoom**](#Zoom)
  Returns the zoom factor associated with the annotated view.

 ## Method Index
 
    [**GetOrigin**](#GetOrigin)
  Retrieves the coordinates of the origin of the 3D viewpoint of the annotated view.
 
    [**GetSightDirection**](#GetSightDirection)
  Retrieves the components of the sight direction of the 3D viewpoint of the annotated view.
 
    [**GetUpDirection**](#GetUpDirection)
  Retrieves the components of the up direction of the 3D viewpoint of the annotated view.
 
    [**Update**](#Update)
  Updates the annotated view: that is to take into account all modifications which occur since last update.

 ## Properties   

   **Parameters:**

     iPath
       The path of the sound file.
    If this path is not empty, the sound replaces the old associated one (if it exists) or creates a new association (if not).
    If this path is empty, the sound is removed.

   **Returns:** 
       The path of the sound file.
    If this path is empty, the annotated view has no associated sound.
 
   Example:  


 ## Methods   

   **Parameters:**

     oOrigin
       The coordinates of the view point origin expressed as an array of 3 variants are:
    
    oOrigin(0) is the X coordinate of the origin
    oOrigin(1) is the Y coordinate of the origin
    oOrigin(2) is the Z coordinate of the origin

   Example:  


   **Parameters:**

     oSight
       The components of the viewpoint sight direction expressed as an array of 3 variants are: 
    
    oSight(0) is the X component of the sight direction
    oSight(1) is the Y component of the sight direction
    oSight(2) is the Z component of the sight direction

   Example:  


   **Parameters:**

     oUp
       The components of the viewpoint up direction expressed as an array of 3 variants are:
    
    oUp(0) is the X component of the up direction
    oUp(1) is the Y component of the up direction
    oUp(2) is the Z component of the up direction

   Example:  
