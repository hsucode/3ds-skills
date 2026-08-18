# CD5Structure (Object)

*** Represents the structure of an ENOVIA V6 object.***  

 **Role**: It represents the structure of an ENOVIA V6 root object on which it is possible to include some sub components.
 Its final purpose is to perform a Partial Open on it, showing only the root and the sub components that were previously included. 
 It is managed by . 

   **See also:** 
   , 

---

 ## Method Index
 
    [**GetRoot**](#GetRoot)
  Returns the root ENOVIA V6 Identifier of the CD5Structure.
 
    [**Include**](#Include)
  Includes an sub component (identified by its ENOVIA V6 Identifier) for a future Partial Open operation.

 ## Methods   

   **Returns:** 
    The CD5ID.
 
   Example:  


   **Parameters:**

     iID
    The ENOIACD5ID of the sub component to include.

   Example:  


---
