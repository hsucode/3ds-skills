# Curve2D (Object)

***    Class defining a curve in 2D Space.***  

---

 ## Property Index
 
    [**Continuity**](#Continuity)
        Returns the highest level of geometric continuity the curve
       possesses.
 
    [**EndPoint**](#EndPoint)
        Returns the end point of the curve.
 
    [**Period**](#Period)
        Returns the period of a periodic curve.
 
    [**StartPoint**](#StartPoint)
        Returns the start point of the curve.

 ## Method Index
 
    [**GetCurvature**](#GetCurvature)
        Returns the curvature and curvature direction at the 
       parameter specified.
 
    [**GetDerivatives**](#GetDerivatives)
        Returns the first, second and third derivatives at the 
       parameter specified.
 
    [**GetEndPoints**](#GetEndPoints)
        Returns the end-points of the curve.
 
    [**GetLengthAtParam**](#GetLengthAtParam)
        Returns the length, measured along the curve, from a given
       parameter to a given parameter.
 
    [**GetParamAtLength**](#GetParamAtLength)
        Returns the parameter at a given length, measured along
       the curve, starting from a given parameter.
 
    [**GetParamExtents**](#GetParamExtents)
        Returns the parametric extents of the curve.
 
    [**GetPointAtParam**](#GetPointAtParam)
        Returns a point on the curve computed from an
       input parameter.
 
    [**GetRangeBox**](#GetRangeBox)
        Returns the range box (or bounding box) of the object
         
The box is axially aligned within the local coordinate
       system of the server.
 
    [**GetTangent**](#GetTangent)
        Returns the unit-vector tangent at the parameter specified.
 
    [**IsPeriodic**](#IsPeriodic)
        Specifies whether a curve is periodic or not.

 ## Properties   

   **Parameters:**

     oLevel
          The maximum geometric continuity level

   **Parameters:**

     oEndPoint
             The end point of the curve

   **Parameters:**

     oPeriod
             The period of the curve.

   **Parameters:**

     oStartPoint
             The start point of the curve

 ## Methods   

   **Parameters:**

     iParam
           The parameter of the chosen point on the curve.
       
     oCurvature[0]
           The curvature at the specified parameter.
       
     oCurvature[1;2]
           The unit-vector of curvature direction at the specified 
       parameter.

   **Parameters:**

     iParam
           The parameter of the chosen point on the curve.
       
     oDerivative[0]
           First degree derivative.
       
     oDerivative[1]
           Second degree derivative.
       
     oDerivative[2]
           Third degree derivative.

   **Parameters:**

     oEndPoints[0]
          The x coordinate of the start point
       
     oEndPoints[1]
          The y coordinate of the start point
       
     oEndPoints[2]
          The x coordinate of the end point
       
     oEndPoints[3]
          The y coordinate of the end point

   **Parameters:**

     iFromParam
          The parameter from which the length is to be measured.
       
     iToParam
            The parameter to which the length is to be measured.
       
     oLength
          The length between the parameters

   **Parameters:**

     iFromParam
           The parameter from which the length needs to be measured.
       
     iLength
             The length of the curve to be measured from iFromParam in
       the logical flow direction of the curve.
       
     oParam
              The computed parameter.

   **Parameters:**

     oParams[0]
          The parameter associated with the start point of the curve
       
     oParams[1]
          The parameter associated with the end point of the curve

   **Parameters:**

     iParam
              The parameter
       
     oPoint
              The X and Y coordinates of the computed 2D space point.

   **Parameters:**

     oBoundPoint[0]
          The minimum x point of the box
       
     oBoundPoint[1]
          The minimum y point of the box
       
     oBoundPoint[2]
          The maximum x point of the box
       
     oBoundPoint[3]
          The maximum y point of the box

   **Parameters:**

     iParam
           The parameter of the chosen point on the curve.
       
     oTangency
           The X and Y coordinates of the unit-vector tangent at the
       specified parameter.

   **Parameters:**

     oPeriodic
          Returns true if the curve is periodic.

---
