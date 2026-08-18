# HybridShapeCircle2PointsRad (Object)

*** Represents the hybrid shape circle object defined using two points and a radius.***  

 **Role**: To access the data of the hybrid shape circle object.
 This data includes:
 
 - The circle two passing points
 - The circle radius
 - The surface that supports the circle
 - The circle orientation
 
 Use the CATIAHybridShapeFactory to create a HybridShapeCircle2PointsRad object.
 
   **See also:** 

---

 ## Property Index
 
    [**Diameter**](#Diameter)
  Returns the circle diameter.
 
    [**DiameterMode**](#DiameterMode)
   Returns or sets the DiameterMode.
 
    [**Orientation**](#Orientation)
  Returns or sets the circle orientation.
 
    [**Pt1**](#Pt1)
  Returns or sets the circle first passing point.
 
    [**Pt2**](#Pt2)
  Returns or sets the circle second passing point.
 
    [**Radius**](#Radius)
  Returns the circle radius.
 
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

 **Example**:
 
 This example retrieves in `HybShpCircleOrientation` the orientation
 of the `HybShpCircle` hybrid shape circle.


   **Parameters:**

     Radius
       The circle radius, expressed as a 

 literal. Succeeds only if DiameterMode is set to False. 
 **Example**:
 
 This example retrieves in `HybShpCircleRadius` the radius
 of the `HybShpCircle` hybrid shape circle.


 ## Methods   

   **Parameters:**

     oGeod
          geodesic type : when TRUE, the circle is geodesic.
