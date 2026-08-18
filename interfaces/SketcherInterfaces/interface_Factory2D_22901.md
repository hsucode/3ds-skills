# Factory2D (Object)

*** Interface to the factory for 2D objects.***  

---

 ## Method Index
 
    [**CreateCircle**](#CreateCircle)
  Creates and returns a 2D circle arc.
 
    [**CreateClosedCircle**](#CreateClosedCircle)
  Creates and returns a closed 2D circle.
 
    [**CreateClosedEllipse**](#CreateClosedEllipse)
  Creates and returns a closed 2D ellipse.
 
    [**CreateControlPoint**](#CreateControlPoint)
  Creates and returns a 2D spline control point.
 
    [**CreateEllipse**](#CreateEllipse)
  Creates and returns a 2D ellipse arc.
 
    [**CreateHyperbola**](#CreateHyperbola)
  Creates and returns a hyperbola.
 
    [**CreateIntersection**](#CreateIntersection)
  Creates and returns the intersection of an object with the sketch.
 
    [**CreateIntersections**](#CreateIntersections)
  Creates and returns the possible intersections of an object with the sketch.
 
    [**CreateLine**](#CreateLine)
  Creates and returns a 2D line.
 
    [**CreateLineFromVector**](#CreateLineFromVector)
  Creates and returns a 2D line.
 
    [**CreateParabola**](#CreateParabola)
  Creates and returns a parabola.
 
    [**CreatePoint**](#CreatePoint)
  Creates and returns a 2D point.
 
    [**CreateProjection**](#CreateProjection)
  Creates and returns the projection of an object on the sketch.
 
    [**CreateProjections**](#CreateProjections)
  Creates and returns the possible projections of an object on the sketch.
 
    [**CreateSpline**](#CreateSpline)
  Creates and returns a 2D b-spline.

 ## Methods   

   **Parameters:**

     iCenterX
          The X coordinate of the circle center
       
     iCenterY
          The Y coordinate of the circle center
       
     iRadius
          The radius of the circle
       
     iStartParam
          The beginning parameter of the circle.
         
This parameter is an angle value between 0 included and 2PI excluded.
       Parameter values are computed from the axis horizontal direction in the
       trigonometrical direction.
       
     iEndParam
          The end parameter of the circle.
         
This parameter may take any value between iStartParam excluded and 4PI 
       included.

   **Parameters:**

     iCenterX
          The X coordinate of the circle center
       
     iCenterY
          The Y coordinate of the circle center
       
     iRadius
          The radius of the circle

   **Parameters:**

     iCenterX
          The X coordinate of the ellipse center
       
     iCenterY
          The Y coordinate of the ellipse center
       
     iMajorX
          The X component of the major axis direction
       
     iMajorY
          The Y component of the Major axis direction
       
     iMajorRadius
          The length of the major axis
       
     iMinorRadius
          The length of the minor axis

   **Parameters:**

     iX
    The X coordinate of point to create
 
     iY
    The Y coordinate of point to create

   **Parameters:**

     iCenterX
          The X coordinate of the ellipse center
       
     iCenterY
          The Y coordinate of the ellipse center
       
     iMajorX
          The X component of the major axis direction
       
     iMajorY
          The Y component of the major axis direction
       
     iMajorRadius
          The length of the major axis
       
     iMinorRadius
          The length of the minor axis
       
     iStartParam
          The beginning parameter of the ellipse.
         
This parameter is an angle value between 0 included and 2PI excluded.
       Parameter values are computed from the major axis direction in the
       trigonometrical direction.
       
     iEndParam
          The end parameter of the ellipse.
         
This parameter may take any value between iStartParam excluded and 4PI 
       included.

   **Parameters:**

     iCenterX
          The X coordinate of the hyperbola center
       
     iCenterY
          The Y coordinate of the hyperbola center
       
     iAxisX
          The X coordinate of the major axis direction
       
     iAxisY
          The Y coordinate of the major axis direction
       
     iMajorRadius
          The length of the major axis
       
     iMinorRadius
          The length of the minor axis

   **Parameters:**

     iGeometry
          The object to intersect with the sketch

   **Parameters:**

     iGeometry
          The object to intersect with the sketch

   **Parameters:**

     iX1
    The X coordinate of line first extremity
 
     iY1
    The Y coordinate of line first extremity
 
     iX2
    The X coordinate of line second extremity
 
     iY2
    The Y coordinate of line second extremity

   **Parameters:**

     iX1
    The X coordinate of the line origin
 
     iY1
    The Y coordinate of the line origin
 
     iUX
    The X component of the line vector
 
     iUY
    The Y component of the line vector

   **Parameters:**

     iCenterX
          The X coordinate of the parabola center
       
     iCenterY
          The Y coordinate of the parabola center
       
     iAxisX
          The X coordinate of the major axis direction
       
     iAxisY
          The Y coordinate of the major axis direction
       
     iFocalDistance
          The parabola focal distance

   **Parameters:**

     iX
    The X coordinate of point to create
 
     iY
    The Y coordinate of point to create

   **Parameters:**

     iGeometry
          The object to project on the sketch

   **Parameters:**

     iGeometry
          The object to project on the sketch

   **Parameters:**

     iPoles
          An array of CATIAPoint2D forming the poles of the b-spline.

---
