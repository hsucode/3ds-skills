# HybridShapeCircleCtrPt (Object)

*** Represents the hybrid shape circle object defined using a center and a point on the circle.***  

 **Role**: To access the data of the hybrid shape circle object.
 This data includes:
 
 - The circle center
 - The point on the circle
 - The surface that supports the circle
 
 Use the CATIAHybridShapeFactory to create a HybridShapeCircleCtrPt object.
 
   **See also:** 

---

 ## Property Index
 
    [**Center**](#Center)
  Returns or sets the circle center.
 
    [**CrossingPoint**](#CrossingPoint)
  Returns or sets the circle passing point.
 
    [**Support**](#Support)
  Returns or sets the circle support surface.

 ## Method Index
 
    [**IsGeodesic**](#IsGeodesic)
  Queries whether the circle is geodesic or not.
 
    [**SetGeometryOnSupport**](#SetGeometryOnSupport)
  Sets GeometryOnSupport of circle.
 
    [**UnsetGeometryOnSupport**](#UnsetGeometryOnSupport)
  Inactivates GeometryOnSupport of circle.

 ## Properties   

 ## Methods   

   **Parameters:**

     oGeod
          geodesic type : when TRUE, the circle is geodesic.
