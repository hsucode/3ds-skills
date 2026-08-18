# SWKLineOfSight (Object)

***  This interface deals with a line of sight of a manikin.***  

---

 ## Property Index
 
    [**Length**](#Length)
  Returns the length of the line of sight, in centimeters.
 
    [**NbDOFs**](#NbDOFs)
  Returns the number of degrees of freedom on the current line of sight.

 ## Method Index
 
    [**ApplyPosition**](#ApplyPosition)
    Applies a new relative position for the line of sight.
 
    [**GetDOF**](#GetDOF)
  Returns a specific degree of freedom of the line of sight.
 
    [**SetPosition**](#SetPosition)
    Sets a new absolute position for the line of sight.

 ## Properties   

 ## Methods   

   **Parameters:**

     piPositionIncrement
      The new position to combine with the line of sight's current position.  

   This array must contain 12 numbers, and msut be initialized
   using the four columns of a transformation matrix.

   The first nine components represent the rotation matrix.  

   The last three components represent the translation vector.  

   Example:  


   **Parameters:**

     piDOFNumber
     The index of the DOF to retrieve.  This parameter must be either 0 or 1.

   **Parameters:**

     piNewPosition
      The new position to place the line of sight.  

   This array must contain 12 numbers, and msut be initialized
   using the four columns of a transformation matrix.

   The first nine components represent the rotation matrix.  

   The last three components represent the translation vector.  

   Example:  


---
