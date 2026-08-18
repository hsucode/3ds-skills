# SchCntrConnect (Object)

***  Manage the a schematic connector.***  

---

 ## Method Index
 
    [**GetTransformMatrix**](#GetTransformMatrix)
  Get the transformation matrix needed to transform 'this' connector to be 
 coincident and aligned with the 'connect to' connector.
 
    [**OKToConnect**](#OKToConnect)
  Query whether 'this' connector can be connected to the specified
 connector, that is, whether their positions are coincident.

 ## Methods   

   **Parameters:**

     iGRRCntr
      Pointer to the image of the 'connect to' connector. 
 
     oDb6Matrix
      Transformation matrix.
   for explanation of this argument.

   Example:  


   **Parameters:**

     iGRRCntr
      Pointer to the image of the 'connect to' connector. 
 
     oBYes
      If TRUE, then it is OK to connect.

   Example:  


---
