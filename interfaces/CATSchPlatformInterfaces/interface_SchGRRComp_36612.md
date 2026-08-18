# SchGRRComp (Object)

***  Manage the graphical representation of a schematic component.***  

---

 ## Method Index
 
    [**GetPosition**](#GetPosition)
  Get the current position of the component.
 
    [**GetRotationAngle**](#GetRotationAngle)
  Get the current rotation angle (from x-axis in radian) of the component.
 
    [**GetScale**](#GetScale)
  Get the current scale factor of the component.
 
    [**GetTransformation2D**](#GetTransformation2D)
  Get the local coordinate reference frame (with respect to absolute
 coordinate system) of the component.
 
    [**SetPosition**](#SetPosition)
  Set the current position of the component.
 
    [**SetRotationAngle**](#SetRotationAngle)
  Set the current rotation angle (from x-axis in radian) of the component.
 
    [**SetScale**](#SetScale)
  Set the current scale factor of the component.
 
    [**SetTransformation2D**](#SetTransformation2D)
  Set the local coordinate reference frame (with respect to absolute
 coordinate system) of the component.

 ## Methods   

   **Parameters:**

     oDb2Position
      The current position of the component.

   Example:  


   **Parameters:**

     oDb1RotationAngleInRad
      The current angle of the component in radian.

   Example:  


   **Parameters:**

     oDb1ScaleFactor
      The current scale factor of the component.

   Example:  


   **Parameters:**

     oDb6TransMatrix
      An double array of 6 members.
   Transformation matrix that defines the local coordinate reference frame
   of the component
   member 1, 2 - defines the x-axis of the local coordinate reference frame.
   member 3, 4 - defines the y-axis of the local coordinate reference frame.
   member 5, 6 - defines the origin of the local coordinate reference frame
   One can also interpret this as the transformation matrix that would move
   the component from the absolute coordinate frame to the current position
   and orientation. As such, the member 5,6 define the translational vector
   Furthemore, rotation angle and scale factor can be calculated from
   member 1 to 4.

   Example:  


   **Parameters:**

     iDb2Position
      The position of the component to be set.

   Example:  


   **Parameters:**

     iDb1RotationAngleInRad
      The rotation angle of the component in radian to be set.

   Example:  


   **Parameters:**

     iDb1ScaleFactor
      The scale factor of the component to be set.

   Example:  


   **Parameters:**

     iDb6TransMatrix
      Transformation matrix to be set.
   See 

 for explanation of this argument.    
 
   Example:  


---
