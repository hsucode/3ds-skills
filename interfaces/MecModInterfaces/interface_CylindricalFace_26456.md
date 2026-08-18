# CylindricalFace (Object)

*** 2-D boundary with a cylindrical geometry.***  

 **Role**: 
 This  object may be, for example, the lateral face of a cylinder. You will create a CylindricalFace object using the 
 , 
 ,  
 or 
 method. Then, you pass it to the operator (such as 
 ).  The lifetime of a CylindricalFace object is limited, see 
.  
 
 **Example:**
 
 This example asks the end user to select a shape to pattern and a cylindrical face, and creates a circular
 pattern of the shape. The cylindrical face specifies the rotation axis.

 
---

 ## Method Index
 
    [**GetDirection**](#GetDirection)
   Returns the direction of the cylindrical face axis

    [**GetOrigin**](#GetOrigin)
  Returns the origin of the cylindrical face axis.

 ## Methods   

   **Parameters:**

     oDirection[0]
      The X Coordinate of the axis direction 
   
     oDirection[1]
      The Y Coordinate of the axis direction
   
     oDirection[2]
      The Z Coordinate of the axis direction

   **Parameters:**

     oOrigin[0]
      The X Coordinate of the axis origin
   
     oOrigin[1]
      The Y Coordinate of the axis origin
   
     oOrigin[2]
      The Z Coordinate of the axis origin

---
