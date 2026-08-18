# Viewpoint3D (Object)

*** Represents the 3D viewpoint.***  

 The 3D viewpoint is the object that stores data which defines how your
 objects are seen to enable their display by a 3D viewer.
 This data includes namely the eye location, also named the origin,
 the distance from the eye to the target, that is to the looked at point
 in the scene, 
 the sight, up, and right directions, defining a 3D axis system with
 the eye location as origin, the projection type chosen among
 perspective (conic) and parallel (cylindric), 
 and the zoom factor.
 The right direction is not exposed in a property, and is automatically
 computed from the sight and up directions.
 
   **See also:** 

---

 ## Property Index
 
    [**FieldOfView**](#FieldOfView)
  Returns or sets the field of view associated with the viewpoint.
 
    [**FocusDistance**](#FocusDistance)
  Returns or sets the focus distance of the viewpoint.
 
    [**ProjectionMode**](#ProjectionMode)
  Returns or sets the projection mode.
 
    [**Zoom**](#Zoom)
  Returns or sets the zoom factor associated with the viewpoint.

 ## Method Index
 
    [**GetOrigin**](#GetOrigin)
  Retrieves the coordinates of the origin of the viewpoint.
 
    [**GetSightDirection**](#GetSightDirection)
  Gets the components of the sight direction of the viewpoint.
 
    [**GetUpDirection**](#GetUpDirection)
  Gets the components of the up direction of the viewpoint.
 
    [**PutOrigin**](#PutOrigin)
  Sets the coordinates of the origin of the viewpoint.
 
    [**PutSightDirection**](#PutSightDirection)
  Sets the components of the sight direction of the viewpoint.
 
    [**PutUpDirection**](#PutUpDirection)
  Sets the components of the up direction of the viewpoint.

 ## Properties   

 **Example:**
 
 This example retrieves in HalfAngle the field of view
 associated with the NiceViewpoint viewpoint.


 **Example:**
 
 This example sets the focus distance of the NiceViewpoint
 viewpoint to 10.


 **Example:**
 
 This example sets the projection mode for the My3DViewer
 3D viewer to catProjectionConic.


 **Example:**
 
 This example retrieves in ZoomFactor the zoom factor associated
 with the NiceViewpoint viewpoint, tests if it is greater than 2,
 and if so, sets it to one and applies it.


 ## Methods   

 **Example:**
 
 This example retrieves the origin of the NiceViewpoint viewpoint
 in the origin variable.


 **Example:**
 
 This example gets the sight direction of the NiceViewpoint


 **Example:**
 
 This example gets the up direction of the NiceViewpoint.


 **Example:**
 
 This example sets the origin of the NiceViewpoint viewpoint.
 to the point with coordinates (10, 25, 15).


 **Example:**
 
 This example sets the sight direction of the NiceViewpoint
 viewpoint to the direction with components (1.414, 1.414, 0).


 **Example:**
 
 This example sets the up direction of the NiceViewpoint
 viewpoint to the direction with components (0, 0, 1).


---
