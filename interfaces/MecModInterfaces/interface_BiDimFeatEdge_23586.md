# BiDimFeatEdge (Object)

*** 1-D boundary belonging to a feature whose topological result is two dimensional.***  

 **Role**: 
 This  object may be, for example, the edge of a surface obtained through the extrusion of a spline. 
 You will create a BiDimFeatEdge object using the 
 , 
 ,  
 or 
 method. Then, you pass it to the operator (such as 
 ).  The lifetime of a BiDimFeatEdge object is limited, see 
.  
 
 **Example:**
 
 This example asks the end user to select an edge, and creates a point on this edge. Here, both 
 TriDimFeatEdge and BiDimFeatEdge objects are proposed to the user.

 
---

---
