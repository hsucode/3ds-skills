# Viewer3D (Object)

*** Represents a 3D viewer.***  

 The 3D viewer aggregates a 3D viewpoint to display a 3D scene.
 In addition, the Viewer3D object manages the lighting, the depth effects,
 the navigation style, and the rendering mode.
 
   **See also:** 
   , , , 

---

 ## Property Index
 
    [**ClippingMode**](#ClippingMode)
  Returns or sets the clipping mode.
 
    [**FarLimit**](#FarLimit)
  Returns or sets the far limit for the far clipping plane.
 
    [**Foggy**](#Foggy)
  Returns or sets the fog mode.
 
    [**Ground**](#Ground)
  Returns or sets the ground displaying mode.
 
    [**LightSources**](#LightSources)
  Returns the viewer's light source collection.
 
    [**LightingIntensity**](#LightingIntensity)
  Returns or sets the lighting intensity.
 
    [**LightingMode**](#LightingMode)
  Returns or sets the lighting mode.
 
    [**NavigationStyle**](#NavigationStyle)
  Returns or sets the navigation style.
 
    [**NearLimit**](#NearLimit)
  Returns or sets the near limit for the near clipping plane.
 
    [**RenderingMode**](#RenderingMode)
  Returns or sets the rendering mode.
 
    [**Viewpoint3D**](#Viewpoint3D)
  Returns or sets the 3D viewpoint of a 3D viewer.

 ## Method Index
 
    [**Rotate**](#Rotate)
  Applies a rotation.
 
    [**Translate**](#Translate)
  Applies a translation.

 ## Properties   

 **Example:**
 
 This example sets the depth effect for the
 My3DViewer 3D viewer to catClippingModeNearAndFar.


 **Example:**
 
 This example sets the far limit for the far clipping plane of the
 My3DViewer 3D viewer to 150 model units.


 **Example:**
 
 This example sets the fog on for the
 My3DViewer 3D viewer:


 **Example:**
 
 This example makes the ground visible for the
 My3DViewer 3D viewer:


 **Example:**
 
 This example retrieves the light source collection for the
 My3DViewer 3D viewer in VPLightSources.


 **Example:**
 
 This example sets the lighting intensity for the My3DViewer
 3D viewer to 0.35.


 **Example:**
 
 This example sets the lighting mode for the My3DViewer
 3D viewer to catInfiniteLightSource.


 **Example:**
 
 This example sets the navigation style for the My3DViewer
 3D viewer to catNavigationWalk.


 **Example:**
 
 This example sets the near limit for the near clipping plane of the
 My3DViewer 3D viewer to 75 model units.


 **Example:**
 
 This example sets the rendering mode for the My3DViewer
 3D viewer to catRenderShadingWithEdges.


 **Example:**
 
 This example retrieves the Nice3DViewpoint 3D viewpoint from
 the My3DViewer 3D viewer.


 ## Methods   

 **Example:**
 
 This applies a rotation of 10 degrees around the Up Direction to
 the contents of the MyViewer3D viewer.


 **Example:**
 
 This applies a translation along (1, 1, 1) to
 the contents of the MyViewer3D viewer.


---
