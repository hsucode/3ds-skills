# AxisSystem (Object)

 The object Axis System 
 A axis system has got one origin point and three orthogonal axes, 
 crossing at the origin point.  

---

 ## Property Index
 
    [**AxisRotationAngle**](#AxisRotationAngle)
  Returns the rotation angle of an axis system.
 
    [**AxisRotationReference**](#AxisRotationReference)
  Returns the reference for the axis rotation.
 
    [**IsCurrent**](#IsCurrent)
  Returns True if the axis system is the current one, else returns False.
 
    [**OriginPoint**](#OriginPoint)
  Returns or sets the geometric point which defines the origin of the axis system.
 
    [**OriginType**](#OriginType)
  Returns or sets the way the origin point is defined.
 
    [**Type**](#Type)
  Returns or sets the type of the axis system.
 
    [**XAxisDirection**](#XAxisDirection)
  Reads or sets the geometric point, line or plane which defines the direction of the X axis.
 
    [**XAxisType**](#XAxisType)
  Reads or sets the way the X axis is specified.
 
    [**YAxisDirection**](#YAxisDirection)
  Reads or sets the geometric point, line or plane which defines the direction of the Y axis.
 
    [**YAxisType**](#YAxisType)
  Reads or sets the way the Y axis is specified.
 
    [**ZAxisDirection**](#ZAxisDirection)
  Reads or sets the geometric point, line or plane which defines the direction of the Z axis.
 
    [**ZAxisType**](#ZAxisType)
  Reads or sets the way the Z axis is specified.

 ## Method Index
 
    [**GetEulerAngles**](#GetEulerAngles)
  Returns the Euler Angles of an axis system.
 
    [**GetOrigin**](#GetOrigin)
  Returns the coordinates X,Y,Z of the origin point of the axis system.
 
    [**GetVectors**](#GetVectors)
  Returns the coordinates X,Y,Z of the axes X and Y of the axis system.
 
    [**GetXAxis**](#GetXAxis)
  Returns the coordinates X,Y,Z of the X axis of the axis system.
 
    [**GetYAxis**](#GetYAxis)
  Returns the coordinates X,Y,Z of the Y axis of the axis system.
 
    [**GetZAxis**](#GetZAxis)
  Returns the coordinates X,Y,Z of the Z axis of the axis system.
 
    [**PutOrigin**](#PutOrigin)
  Defines the coordinates X,Y,Z of the origin point of the axis system.
 
    [**PutVectors**](#PutVectors)
  Defines the coordinates X,Y,Z of the axes X and Y of the axis system.
 
    [**PutXAxis**](#PutXAxis)
  Defines the coordinates X,Y,Z of the X axis of the axis system.
 
    [**PutYAxis**](#PutYAxis)
  Defines the coordinates X,Y,Z of the Y axis of the axis system.
 
    [**PutZAxis**](#PutZAxis)
  Defines the coordinates X,Y,Z of the Z axis of the axis system.

 ## Properties   

 **Example:**
 The following example returns in isCurrent
 True if the axis system axisSystem is the current one : 

 The following example sets the axis system axisSystem as the current one : 


 The following example sets the axis system axisSystem as not the current one : 


 **Example:**
 The following example sets the point Point.1 of the Geometrical Set 
 Geometrical Set.1 as the origin point of the axis system AxisSystem0:
 

 **Example:**
 The following example prints the origin type :

 The following example sets the origin type to 1 : 


 **Example:**
 The following example returns in type1
 the type of the axis system axisSystem1: 

 The following example sets the type of the axis system axisSystem1 as standard: 

 The following example sets the type of the axis system axisSystem1 as axis rotation: 

 
 The following example sets the type of the axis system axisSystem1 as datum (explicit): 


 **Example:**
 The following example sets the point Point.1 of the Geometrical Set 
 Geometrical Set.1
 as the direction of the X axis of the axis system AxisSystem0:


 **Example:**
 The following example prints the X axis type :

 The following example sets the X axis type to 1 : 


 **Example:**
 The following example sets the point Point.1 of the Geometrical Set Geometrical Set.1
 as the direction of the Y axis of the axis system AxisSystem0:


 **Example:**
 The following example prints the Y axis type :

 The following example sets the Y axis type to 1 : 


 **Example:**
 The following example sets the point Point.1 of the Geometrical Set Geometrical Set.1
 as the direction of the Z axis of the axis system AxisSystem0:


 **Example:**
 The following example prints the Z axis type :

 The following example sets the Z axis type to 1 : 


 ## Methods   

   **Parameters:**

     oOrigin
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the origin point of the axis system.

 **Example:**
 The following example retrieves in originCoord the coordinates 
 of the origin point of the axisSystem axis system:


   **Parameters:**

     oVectorX
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the X axis vector of the axis system.
 
     oVectorY
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the Y axis vector of the axis system.

 **Example:**
 The following example retrieves in vectorXCoord and vectorYCoord
 the coordinates of the vectors of the axisSystem axis system:


   **Parameters:**

     oXAxis
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the X axis of the axis system.

 **Example:**
 The following example retrieves in XAxisCoord the coordinates 
 of the X axis of the axisSystem axis system:


   **Parameters:**

     oYAxis
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the Y axis of the axis system.

 **Example:**
 The following example retrieves in YAxisCoord the coordinates 
 of the Y axis of the axisSystem axis system:


   **Parameters:**

     oZAxis
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the Z axis of the axis system.

 **Example:**
 The following example retrieves in ZAxisCoord the coordinates 
 of the Z axis of the axisSystem axis system:


   **Parameters:**

     iOrigin
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the origin point of the axis system.

 **Example:**
 The following example puts in originCoord the new coordinates of 
 the origin point of the axisSystem axis system:


   **Parameters:**

     iVectorX
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the X axis vector of the axis system.
 
     iVectorY
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the Y axis vector of the axis system.

 **Example:**
 The following example modifies in vectorXCoord and vectorYCoord
 the coordinates of the vectors of the axisSystem axis system:


   **Parameters:**

     iXAxis
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the X axis of the axis system.

 **Example:**
 The following example puts in XAxisCoord the new coordinates of 
 the X axis of the axisSystem axis system:


   **Parameters:**

     iYAxis
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the Y axis of the axis system.

 **Example:**
 The following example puts in XAxisCoord the new coordinates of 
 the Y axis of the axisSystem axis system:


   **Parameters:**

     iZAxis
      A Safe Array made up of 3 doubles: X, Y, Z, representing the 
   coordinates in model space of the Z axis of the axis system.

 **Example:**
 The following example puts in ZAxisCoord the new coordinates of 
 the Z axis of the axisSystem axis system:


---
