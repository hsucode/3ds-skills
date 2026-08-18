# RectilinearTriDimFeatEdge (Object)

*** 1-D boundary belonging to a feature whose topological result is three dimensional, the boundary having a rectilinear geometry.***  

 **Role**: 
 This  object may be, for example, the edge of a Pad resulting from the extrusion of a square.  You will create a RectilinearTriDimFeatEdge object using the 
 , 
 ,  
 or 
 method. Then, you pass it to the operator (such as 
 ).  The lifetime of a RectilinearTriDimFeatEdge object is limited, see 
.  
 
 **Example:**
 
 This example asks the end user to select a face, a rectilinear edge, and creates a hole.
 The rectilinear edge specifies the hole direction. It may be a RectilinearTriDimFeatEdge, a RectilinearBiDimFeatEdge
 or a RectilinearMonoDimFeatEdge.

 
---

 ## Method Index
 
    [**GetDirection**](#GetDirection)
   Returns the direction of the rectilinear edge

    [**GetOrigin**](#GetOrigin)
  Returns the origin of the the rectilinear edge.

 ## Methods   

   **Parameters:**

     oDirection[0]
      The X Coordinate of the direction
   
     oDirection[1]
      The Y Coordinate of the direction
   
     oDirection[2]
      The Z Coordinate of the direction

   **Parameters:**

     oOrigin[0]
      The X Coordinate of the rectilinear edge origin
   
     oOrigin[1]
      The Y Coordinate of the rectilinear edge origin
   
     oOrigin[2]
      The Z Coordinate of the rectilinear edge origin

---
