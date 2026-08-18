# HybridShapeCircleCtrRad (Object)

*** Represents the hybrid shape circle object defined using a center and a radius.***  

 **Role**: To access the data of the hybrid shape circle object.
 This data includes:
 
 - The circle center
 - The circle radius
 - The surface that supports the circle
 
 Use the CATIAHybridShapeFactory to create a HybridShapeCircleCtrRad object.
 
   **See also:** 

---

 ## Property Index
 
    [**Center**](#Center)
  Returns or sets the circle center.
 
    [**Diameter**](#Diameter)
  Returns the circle diameter.
 
    [**DiameterMode**](#DiameterMode)
   Returns or sets the DiameterMode.
 
    [**FirstDirection**](#FirstDirection)
   Returns or sets the first direction used to set the angles reference.
 
    [**Radius**](#Radius)
  Returns the circle radius.
 
    [**Support**](#Support)
  Returns or sets the circle support surface.

 ## Method Index
 
    [**GetSecondDirection**](#GetSecondDirection)
  Gets the second direction on the plane to compute the point (for stability).
 
    [**IsGeodesic**](#IsGeodesic)
  Queries whether the circle is geodesic or not.
 
    [**SetGeometryOnSupport**](#SetGeometryOnSupport)
  Sets GeometryOnSupport of circle.
 
    [**SetSecondDirection**](#SetSecondDirection)
  Sets the second direction on the plane to compute the point (for stability).
 
    [**UnsetGeometryOnSupport**](#UnsetGeometryOnSupport)
  Inactivates GeometryOnSupport of circle.

 ## Properties   

 **Example**:
 
 This example retrieves in `myHybridShapeDirection` the first direction 
 of the `HybShpCircle` hybrid shape circle feature


   **See also:** 

 ## Methods   

   **Parameters:**

     oDirX,
    oDirY, oDirZ.      second direction

   **See also:** 

   **Parameters:**

     oGeod
          geodesic type : when TRUE, the circle is geodesic.

   **Parameters:**

     iDirX,
    iDirY, iDirZ.      second direction

   **See also:** 
