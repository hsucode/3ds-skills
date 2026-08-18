# SchMovable (Object)

***  Manage the transformation of a schematic component.***  

---

 ## Method Index
 
    [**Rotate**](#Rotate)
  Rotate a schematic object with an angle in radian.
 
    [**Scale**](#Scale)
  Scale a schematic object with a scale factor.
 
    [**ScaleSelectedObjects**](#ScaleSelectedObjects)
  Scale a list of schematic objects with a scale factor.
 
    [**Transform**](#Transform)
  Transform a schematic object with a transformation matrix.
 
    [**Translate**](#Translate)
  Translate a schematic object with a vector.

 ## Methods   

   **Parameters:**

     iDb1RotationAngleInRadian
      Rotation angle (from x-axis) in radian.

   Example:  


   **Parameters:**

     oDb1ScaleFactor
      The current scale factor of the component.

   Example:  


   **Parameters:**

     iLCntblToScale
      List of selected objects to scale.
 
     oDb1ScaleFactor
      The current scale factor.

   Example:  


   **Parameters:**

     iDb6TransMatrix
      Transformation matrix.
   See 

   for explanation of this argument.

   Example:  


   **Parameters:**

     iDb2Vector
      X-Y components of a translation vector.

   Example:  


---
