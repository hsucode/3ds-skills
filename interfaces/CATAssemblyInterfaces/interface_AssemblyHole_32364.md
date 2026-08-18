# AssemblyHole (Object)

*** Represents the AssemblyHole object.***  

---

 ## Property Index
 
    [**AnchorMode**](#AnchorMode)
  Returns or sets the hole anchor mode.
 
    [**BottomAngle**](#BottomAngle)
  Returns the hole bottom angle.
 
    [**BottomLimit**](#BottomLimit)
  Returns the hole bottom limit.
 
    [**BottomType**](#BottomType)
  Returns or sets the hole bottom type.
 
    [**Diameter**](#Diameter)
  Returns the hole diameter.
 
    [**HeadAngle**](#HeadAngle)
  Returns the hole head angle.
 
    [**HeadDepth**](#HeadDepth)
  Returns the hole head depth.
 
    [**HeadDiameter**](#HeadDiameter)
  Returns the hole head diameter.
 
    [**Sketch**](#Sketch)
  Returns the hole positioning sketch.
 
    [**SketchComponent**](#SketchComponent)
  Returns the component containing the hole positioning sketch.
 
    [**Type**](#Type)
  Returns or sets the hole type.

 ## Method Index
 
    [**GetDirection**](#GetDirection)
  Retrieves the hole direction vector components.
 
    [**GetOrigin**](#GetOrigin)
  Retrieves the origin point to which the hole is anchored.
 
    [**SetDirection**](#SetDirection)
  Sets the hole axis direction.

 ## Properties   

 **Example:**
 The following example saves in holeAnchorMode the anchor mode of
 the hole assemblyHole and sets it so that the anchor mode will now be
 set to the middle of its head.


 **Example:**
 The following example saves in holeBottomType the bottom type of
 the hole assemblyHole and sets it so that the bottom will now be
 a V-like one.


 **Example:**
 The following example retrieves in sketch the positioning sketch of
 the hole assemblyHole.


 **Example:**
 The following example retrieves in skComp the component 
 that contains the positioning sketch of
 the hole assemblyHole.


 **Example:**
 The following example saves in holeType the type of
 the hole assemblyHole, and then sets it so that it will now be 
 a tapered hole.


 ## Methods   

   **Parameters:**

     ioDirection
      The direction vector components, as a  safe array made up of three doubles: X, Y, Z

   The array must be previously initialized.
 
 **Example:**
 The following example returns in dirArray the direction vector
 components of the hole assemblyHole.


   **Parameters:**

     ioOrigin
      The hole origin point coordinates, as a  safe array made up of three doubles: X, Y, Z

   The array must be previously initialized.
 
 **Example:**
 The following example returns in coordArray the coordinates of
 the hole assemblyHole.


   **Parameters:**

     iLine
      The hole axis direction, as a reference to a line or an edge.
 
     iLineComp
      The component containing the axis direction
 
 **Example:**
 The following example sets the axis direction of
 the hole assemblyHole with the dirRef line
 of the component dirComp.


---
