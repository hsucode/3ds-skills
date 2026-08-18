# PlanarFace (Object)

*** 2-D boundary with a planar geometry.***  

 **Role**: 
 This  object may be, for example, the face of a cube. You will create a PlanarFace object using the 
 , 
 ,  
 or 
 method. Then, you pass it to the operator (such as 
 ).  The lifetime of a PlanarFace object is limited, see 
.  
 
 **Example:**
 
 This example asks the end user to select a face and two planar faces, and creates a draft on these faces:

 
---

 ## Method Index
 
    [**GetFirstAxis**](#GetFirstAxis)
   Returns the planar face first axis

    [**GetOrigin**](#GetOrigin)
  Returns the origin of the planar face.
 
    [**GetSecondAxis**](#GetSecondAxis)
   Returns the planar face second axis.

 ## Methods   

   **Parameters:**

     oFirstAxis[0]
      The X Coordinate of the planar face first axis
   
     oFirstAxis[1]
      The Y Coordinate of the planar face first axis
   
     oFirstAxis[2]
      The Z Coordinate of the planar face first axis

   **Parameters:**

     oOrigin[0]
      The X Coordinate of the planar face origin
   
     oOrigin[1]
      The Y Coordinate of the planar face origin
   
     oOrigin[2]
      The Z Coordinate of the planar face origin

   **Parameters:**

     oSecondAxis[0]
       The X Coordinate of the planar face second axis
   
     oSecondAxis[1]
      The Y Coordinate of the planar face second axis
   
     oSecondAxis[2]
      The Z Coordinate of the planar face second axis

---
