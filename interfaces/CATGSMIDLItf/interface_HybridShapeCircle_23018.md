# HybridShapeCircle (Object)

*** Represents the hybrid shape circle object.***  

 **Role**: To access the data of the hybrid shape circle object.
 This data includes:
 
 - The circle radius
 - Two circle center
 - The circle arc limitation mode
 - The circle start and end angles
 
 All interfaces for different type of circle derivates HybridShapeCircle. 
  Use the CATIAHybridShapeFactory to create a HybridShapeCircle objects.
 
   **See also:** 

---

 ## Property Index
 
    [**AxisComputation**](#AxisComputation)
  Returns or sets the axis computation mode.
 
    [**AxisDirection**](#AxisDirection)
  **Role**: To get_Direction on the object.
 
    [**EndAngle**](#EndAngle)
  Returns the circle end angle.
 
    [**StartAngle**](#StartAngle)
  Returns the circle start angle.

 ## Method Index
 
    [**GetAxis**](#GetAxis)
  Returns the axis of the Circle.
 
    [**GetCenter**](#GetCenter)
  Gets the mathematical center of the circle.
 
    [**GetFreeCenter**](#GetFreeCenter)
  Returns the circle center.
 
    [**GetFreeRadius**](#GetFreeRadius)
  Returns the circle radius.
 
    [**GetLimitation**](#GetLimitation)
  Gets the limitation type for the circle.
 
    [**SetLimitation**](#SetLimitation)
  Set the circle limitation type.

 ## Properties   

 **Role**: To get_Direction on the object. 

   **Parameters:**

     oDir
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Example**:
 
 This example retrieves in `ShpCircleEndAngle` the end angle
 of the `ShpCircle` hybrid shape circle.


 **Example**:
 
 This example retrieves in `ShpCircleStartAngle` the end angle
 of the `ShpCircle` hybrid shape circle.


 ## Methods   

   **Parameters:**

     iType
        Type of axis to be retrived.
     3 - CATGSMAxisLineType_NormalToCircle   
     2 - CATGSMAxisLineType_NormalToDirection
     1 - CATGSMAxisLineType_AlignedWithDirection
   
     oAxis
        Reference to the element.
 
 **Example**:
 
 This example retrieves the axis of the circle.
 `HybShpCircle` hybrid shape circle.


   **Parameters:**

     oCenterX,
    oCenterY, oCenterZ,      circle center

   **Parameters:**

     oCenter
       The circle center. It is returned as an array of three coordinates in SafeArrayVariant
 
 **Example**:
 
 This example retrieves in `HybShpCircleCenter` the center
 of the `HybShpCircle` hybrid shape circle.

 You can access each center coordinate as follows:
  
    `x` is in `HybShpCircleCenter(0)`
    `y` is in `HybShpCircleCenter(1)`
    `z` is in `HybShpCircleCenter(2)`

   **Parameters:**

     oRadius
       The circle radius
 
 **Example**:
 
 This example retrieves in `HybShpCircleRadius` the radius
 of the `HybShpCircle` hybrid shape circle.


   **Parameters:**

     oLimit
    (Angles = 0, Whole = 1, Trimmed = 2, Complementary = 3).
      circle limitation

   **Parameters:**

     iLimitation
      The circle limitation type
   **Legal values**:
   
     0 Angles
     1 Whole
     2 Trimmed
     3 Complementary

 **Example**:
 
 This example sets the limitiation type
 of the `ShpCircle` hybrid shape circle to trimmed.


---
