# Measurable (Object)

   The interface to access a CATIAMeasurable  
 Get measurements on the object.  

 Two types of measurement can be done:
 
  itself : gives dimensions related to the object itself (ex the radius of a circle).
  between : gives dimensions related to another object (ex the distance between two products). 
 A restriction occurs for distance between: bodies (CATBody) cannot be measured.

 Methods on VOLUME   : GetVolume
                       GetArea
                       GetCOG
 
 Methods on SURFACE  : GetArea
                       GetCOG
                       GetPerimeter
 
 Methods on PLANE    : GetArea
                       GetCOG
                       GetPlane
 
 Methods on CYLINDER : GetArea
                       GetCOG
                       GetAxis
                       GetPointsOnAxis
                       GetRadius
 
 Methods on CONE     : GetArea
                       GetCOG
                       GetAxis
                       GetPointsOnAxis
                       GetAngle

 Methods on SPHERE   : GetArea
                       GetCOG
                       GetRadius
                       GetCenter
 
 Methods on CURVE    : GetLength
                       GetCOG
                       GetPointsOnCurve
 
 Methods on LINE     : GetLength
                       GetCOG
                       GetPointsOnCurve
                       GetDirection 

 Methods on CIRCLE   : GetLength
                       GetCOG
                       GetPointsOnCurve
                       GetRadius
                       GetCenter
                       GetAngle
                       GetAxis
 
 Methods on POINT     : GetPoint
 
 Methods on AXIS SYST : GetAxisSystem
---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns the Angle of a circle or cone.
 
    [**Area**](#Area)
  Returns the area of the surface or wet area from volume.
 
    [**GeometryName**](#GeometryName)
  Returns the name of the geometry of the measured object.
 
    [**Length**](#Length)
  Returns the Length of a curve.
 
    [**Perimeter**](#Perimeter)
  Returns the perimeter of a surface.
 
    [**Radius**](#Radius)
  Returns the radius of an arc, cylinder or sphere.
 
    [**Volume**](#Volume)
  Returns the volume.

 ## Method Index
 
    [**GetAngleBetween**](#GetAngleBetween)
  Compute the angle between the CATIAMeasurable and another.
 
    [**GetAxis**](#GetAxis)
  Retrieves the axis vector of the cylinder or a cone.
 
    [**GetAxisSystem**](#GetAxisSystem)
  Retrieves the information of the axis system.
 
    [**GetCOG**](#GetCOG)
  Retrieves the position of the center of gravity of a surface and volume .
 
    [**GetCenter**](#GetCenter)
  Retrieves the position of the center of a circle or sphere.
 
    [**GetDirection**](#GetDirection)
  Retrieves the direction of the line.
 
    [**GetMinimumDistance**](#GetMinimumDistance)
  Compute the minimum distance between the CATIAMeasurable and another.
 
    [**GetMinimumDistancePoints**](#GetMinimumDistancePoints)
  Compute the points corresponding to the minimum distance between the two references.
 
    [**GetPlane**](#GetPlane)
  Retrieves informations of the plane.
 
    [**GetPoint**](#GetPoint)
  Retrieves the position of the point.
 
    [**GetPointsOnAxis**](#GetPointsOnAxis)
  Retrieves the the characteristic points of the axis with respect of the size of the revolution object.
 
    [**GetPointsOnCurve**](#GetPointsOnCurve)
  Retrieves the the characteristic points of the curve : the start point, the middle point and the end point.

 ## Properties   

 ## Methods   

   **Parameters:**

     oVector
       The axis vector of the cylinder or a cone with respect to the product coordinate system:
    
    oAxisVector(0) is the X direction
    oAxisVector(1) is the Y direction
    oAxisVector(2) is the Z direction

   Example:  


   **Parameters:**

     oCoordinates
       The information of the axis system with respect to the product coordinate system:
    
    oComponents(0) is the X coordinate of the origin of the axis system
    oComponents(1) is the Y coordinate of the origin of the axis system
    oComponents(2) is the Z coordinate of the origin of the axis system
    oComponents(3) is the X coordinate of the first direction of the axis system
    oComponents(4) is the Y coordinate of the first direction of the axis system
    oComponents(5) is the Z coordinate of the first direction of the axis system
    oComponents(6) is the X coordinate of the second direction of the axis system
    oComponents(7) is the Y coordinate of the second direction of the axis system
    oComponents(8) is the Z coordinate of the second direction of the axis system
    oComponents(9) is the X coordinate of the third direction of the axis system
    oComponents(10) is the Y coordinate of the third direction of the axis system
    oComponents(11) is the Z coordinate of the third direction of the axis system

   Example:  


   **Parameters:**

     oCoordinates
       The position of the center of gravity with respect to the product coordinate system:
    
    oCoordinates(0) is the X coordinate
    oCoordinates(1) is the Y coordinate
    oCoordinates(2) is the Z coordinate

   Example:  


   **Parameters:**

     oCoordinates
       The position of the center  with respect to the product coordinate system:
    
    oCoordinates(0) is the X coordinate
    oCoordinates(1) is the Y coordinate
    oCoordinates(2) is the Z coordinate

   Example:  


   **Parameters:**

     oDirection
       The direction of the line with respect to the product coordinate system:
    
    oDirection(0) is the X direction
    oDirection(1) is the Y direction
    oDirection(2) is the Z direction

   Example:  


   **Parameters:**

     oCoordinates
       The information of the axis system with respect to the product coordinate system:
    
    oComponents(0) is the X coordinate of the origin of the axis system
    oComponents(1) is the Y coordinate of the origin of the axis system
    oComponents(2) is the Z coordinate of the origin of the axis system
    oComponents(3) is the X coordinate of the first direction of the axis system
    oComponents(4) is the Y coordinate of the first direction of the axis system
    oComponents(5) is the Z coordinate of the first direction of the axis system

   Example:  


   **Parameters:**

     oComponents
       The informations of the plane with respect to the product coordinate system:
    
    oComponents(0) is the X coordinate of the origin
    oComponents(1) is the Y coordinate of the origin
    oComponents(2) is the Z coordinate of the origin
    oComponents(3) is the X coordinate of the first direction of the plane
    oComponents(4) is the Y coordinate of the first direction of the plane
    oComponents(5) is the Z coordinate of the first direction of the plane
    oComponents(6) is the X coordinate of the second direction of the plane
    oComponents(7) is the Y coordinate of the second direction of the plane
    oComponents(8) is the Z coordinate of the second direction of the plane

   Example:  


   **Parameters:**

     oCoordinates
       The coordinate of the point with respect to the product coordinate system:
    
    oCoordinates(0) is the X coordinate
    oCoordinates(1) is the Y coordinate
    oCoordinates(2) is the Z coordinate

   Example:  


   **Parameters:**

     oCoordinates
       The information of the characteristic points with respect to the product coordinate system:
    
    oCoordinates(0) is the X coordinate of the centerpoint of the axis
    oCoordinates(1) is the Y coordinate of the centerpoint of the axis
    oCoordinates(2) is the Z coordinate of the centerpoint of the axis
    oCoordinates(3) is the X coordinate of the startpoint of the axis
    oCoordinates(4) is the Y coordinate of the startpoint of the axis
    oCoordinates(5) is the Z coordinate of the startpoint of the axis
    oCoordinates(6) is the X coordinate of the endpoint of the axis
    oCoordinates(7) is the Y coordinate of the endpoint of the axis
    oCoordinates(8) is the Z coordinate of the endpoint of the axis

   Example:  


   **Parameters:**

     oCoordinates
       The information of the characteristic points of the curve with respect to the product coordinate system:
    
    oCoordinates(0) is the X coordinate of the startpoint of the curve
    oCoordinates(1) is the Y coordinate of the startpoint of the curve
    oCoordinates(2) is the Z coordinate of the startpoint of the curve
    oCoordinates(3) is the X coordinate of the midpoint of the curve
    oCoordinates(4) is the Y coordinate of the midpoint of the curve
    oCoordinates(5) is the Z coordinate of the midpoint of the curve
    oCoordinates(6) is the X coordinate of the endpoint of the curve
    oCoordinates(7) is the Y coordinate of the endpoint of the curve
    oCoordinates(8) is the Z coordinate of the endpoint of the curve

   Example:  


---
