# HybridShapeLineAngle (Object)

*** Line defined from a reference curve, a plane or a surface, a point and an angle.***  

 **Role**: Allows to access data of the the line feature created with 
 an angle to a curve.---

 ## Property Index
 
    [**Angle**](#Angle)
  **Role**: Get the angle to the reference curve of the line.
 
    [**BeginOffset**](#BeginOffset)
  **Role**: Get the start length of the line.
 
    [**Curve**](#Curve)
  **Role**: Get the reference curve.
 
    [**EndOffset**](#EndOffset)
  **Role**: Get the end length of the line.
 
    [**Geodesic**](#Geodesic)
  **Role**: Get geodesic mode.
 
    [**Orientation**](#Orientation)
  **Role**: Get the line orientation.
 
    [**Point**](#Point)
  **Role**: Get the starting point of the line.
 
    [**Surface**](#Surface)
  **Role**: Get the support surface.

 ## Method Index
 
    [**GetLengthType**](#GetLengthType)
  Gets the length type
 Default is 0.
 
    [**GetSymmetricalExtension**](#GetSymmetricalExtension)
  Gets whether the symmetrical extension of the line is active.
 
    [**SetLengthType**](#SetLengthType)
  Sets the length type
 Default is 0.
 
    [**SetSymmetricalExtension**](#SetSymmetricalExtension)
  Sets the symmetrical extension of the line (start = -end).

 ## Properties   

 **Role**: Get the angle to the reference curve of the line.

   **Parameters:**

     oAngle
      angle

 **Role**: Get the start length of the line.

   **Parameters:**

     oStart
      start length

 **Role**: Get the reference curve.

   **Parameters:**

     oCurve
      reference curve.

 **Role**: Get the end length of the line.

   **Parameters:**

     oEnd
      end length

 **Role**: Get geodesic mode.
 If geodesic, the line lies on the support surface, otherwise
 the surface is only used to compute the line direction.

   **Parameters:**

     oGeod
      Geodesic boolean

 **Role**: Get the line orientation.
 Orientation allows to reverse the line direction from the reference point.
 For a line of L length, it is the same as creating this line with -L length.

   **Parameters:**

     oOrientation
      orientation : can be 1 or -1

 **Role**: Get the starting point of the line.

   **Parameters:**

     oPoint
      starting point.

 **Role**: Get the support surface.

   **Parameters:**

     oSurface
      support surface.

 ## Methods   

   **Parameters:**

     oType
      The length type = 0 : length               - the line is limited by its extremities
                   = 1 : infinite             - the line is infinite
                   = 2 : infinite start point - the line is infinite on the side of the start point
                   = 3 : infinite end point   - the line is infinite on the side of the end point

   **Parameters:**

     oSym
          Symetry flag

   **Parameters:**

     iType
      The length type = 0 : length               - the line is limited by its extremities
                   = 1 : infinite             - the line is infinite
                   = 2 : infinite start point - the line is infinite on the side of the start point
                   = 3 : infinite end point   - the line is infinite on the side of the end point

   **Parameters:**

     iSym
          Symetry flag

---
