# Spline2D (Object)

***    Class defining a spline in 2D Space.***  

  A 2D spline is defined by its constituting
   control points.---

 ## Method Index
 
    [**GetControlPoints**](#GetControlPoints)
   Returns the control points making up the spline.
 
    [**GetNumberOfControlPoints**](#GetNumberOfControlPoints)

 Returns the number of Control Points of the Spline

    [**InsertControlPointAfter**](#InsertControlPointAfter)
   Inserts control points in the spline.

 ## Methods   

   **Parameters:**

     oCtrlPoints
     The control points of the spline
 
 **Example:**
 The following example fetches the list of control points defining the  

 splinemySpline:


   **Parameters:**

     oNumber
          The number of control points*

   **Parameters:**

     iCtrlPoint
     The new point to be inserted. (@see CATIAPoint2D and CATIAControlPoint2D  

   for more information).
  
     iPosition
     The position at which to insert the point.  

  To insert a new control point as the first element, set iPosition to 0.
 
 **Example:**
 The following example inserts a control point myCtrlPoint as the second  

 element of the splinemySpline:


---
