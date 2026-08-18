# AssemblyPocket (Object)

*** Represents the AssemblyPocket object.***  

---

 ## Property Index
 
    [**DirectionOrientation**](#DirectionOrientation)
  Returns or sets the pocket direction orientation.
 
    [**DirectionType**](#DirectionType)
  Returns or sets the pocket direction type.
 
    [**FirstLimit**](#FirstLimit)
  Returns the first pocket limit.
 
    [**IsSymmetric**](#IsSymmetric)
  Returns or sets the pocket symmetry flag.
 
    [**SecondLimit**](#SecondLimit)
  Returns the second pocket limit.
 
    [**Sketch**](#Sketch)
  Returns the pocket sketch.
 
    [**SketchComponent**](#SketchComponent)
  Returns the component containing the pocket sketch.

 ## Method Index
 
    [**GetDirection**](#GetDirection)
  Retrieves the pocket direction vector components.
 
    [**ReverseInnerSide**](#ReverseInnerSide)
  Reverses the pocket inner side when the profile is open.
 
    [**SetDirection**](#SetDirection)
  Sets the pocket associated direction.

 ## Properties   

 **Example:**
 The following example saves in dirOrientation the direction orientation of
 the pocket assemblyPocket, and then sets it so that the direction will be now inversed.


 **Example:**
 The following example saves in dirType the direction type of
 the pocket assemblyPocket, and then sets it so that the direction
 will be now normal to the sketch.


 **Example:**
 The following example returns in firstLimit the first limit of
 the pocket assemblyPocket.


 **TRUE** if the pocket is symmetric with respect to the base sketch,
 and **FALSE** otherwise. 
 
 **Example:**
 The following example saves in symFlag the symmetry flag of
 the pocket assemblyPocket, and then sets it so that it will be now symmetric
 with respect to the base sketch.


 **Example:**
 The following example returns in secondLimit the second limit of
 the pocket assemblyPocket.


 **Example:**
 The following example retrieves in sketch the sketch on which
 the pocket assemblyPocket is built.


 **Example:**
 The following example retrieves in skComp the component 
 that contains the sketch of
 the pocket assemblyPocket is built.


 ## Methods   

   **Parameters:**

     ioDirection
      The pocket direction vector components, as a  safe array made up of three doubles: X, Y, Z

   The array must be previously initialized.
 
 **Example:**
 The following example retrieves in dirArray the direction vector
 components of the pocket assemblyPocket.


 **Example:**
 The following example reverses the current inner side of
 the pocket assemblyPocket.


   **Parameters:**

     iLine
     The pocket associated direction, as a reference to a line or an edge.
 
     iLineComp
     The component containing the associated direction reference
 
 **Example:**
 The following example sets the associated direction of
 the pocket assemblyPocket using the dirRef line
 of the component dirComp.


---
