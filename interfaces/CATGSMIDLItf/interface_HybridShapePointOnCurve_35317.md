# HybridShapePointOnCurve (Object)

*** Represents the hybrid shape point on a curve.***  

 **Role**: To access the data of the point object created on a curve.
 This data includes:
 
  - The curve onto which the point is created
  - The reference point from which the point is created
  - The curvilinear distance from the reference point
  - The ratio of distance with respect to the curve length
  - The distance stored value type, either distance or ratio
  - The curve orientation
  - The distance type, either geodesic or euclidean.
  - The direction along which point is created with specified distance.
 
 Use the  to create a HybridShapePointOnCurve object.
---

 ## Property Index
 
    [**Curve**](#Curve)
  Returns or sets the curve onto which the point is or should be created.
 
    [**Direction**](#Direction)
  Returns or sets the direction along which the point is or should be created.
 
    [**DistanceType**](#DistanceType)
  Returns or sets the distance type.
 
    [**Offset**](#Offset)
  Returns the distance to the reference point.
 
    [**OnCurveType**](#OnCurveType)
  Returns or sets the OnCurve type for created point on curve.
 
    [**Orientation**](#Orientation)
  Returns or sets the curve orientation.
 
    [**Point**](#Point)
  Returns or sets the reference point.
 
    [**Ratio**](#Ratio)
  Returns the distance ratio to the reference point.
 
    [**Type**](#Type)
  Returns the distance stored value type.

 ## Properties   

 **Example**
 
 This example retrieves in `Dir` the  direction for the `PointOnCurve` hybrid shape feature.
