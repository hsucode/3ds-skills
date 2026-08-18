# Layout2DFactory (Object)

*** ***  

---

 ## Method Index
 
    [**Create2DLayout**](#Create2DLayout)
  Create the 2DLayout associated to the 3D mechanical feature tha implement this interface.

 ## Methods   

   **Parameters:**

     CATBSTR
    iStandardName The standard name to apply to the new layout.
 
     oLayout
    The created 2DLayout. This feature is unique for a given 3D context feature. Consequently
 requesting this interface on a 3D feature that is already associated to a 2DLayout
 feature will fail. You must first request for any existing 2DLayout via 

 method using CATLayoutRoot key parameter to check for 2DLayout pre-existing feature as follow :  


---
