# HybridShapeConic (Object)

*** Represents the hybrid shape conic object.***  

 **Role**: To access the data of the hybrid shape conic object.
 This data includes:
 
 - The start point and its associated tangent contraint
 - The end point and its associated tangent contraint
 - The supporting plane
 - The tangent intersection point
 - The conic parameter: p = 0.5 (parabola), 0<=p<=0.5 (ellipse), 0.5<= p <=1.0 (hyperbola)
 
 Use the  to create a HybridShapeConic object.
---

 ## Property Index
 
    [**ConicParameter**](#ConicParameter)
  Returns or sets the  conic parameter.
 
    [**ConicUserTol**](#ConicUserTol)
  Gets or sets the  conic User Tolerance.
 
    [**EndPoint**](#EndPoint)
  Returns or sets the conic end point.
 
    [**EndTangent**](#EndTangent)
  Returns or sets the tangent direction at the conic end point.
 
    [**StartPoint**](#StartPoint)
  Returns or sets the conic start point.
 
    [**StartTangent**](#StartTangent)
  Returns or sets the tangent direction at the conic start point.
 
    [**SupportPlane**](#SupportPlane)
  Returns or sets the conic supporting plane.
 
    [**TangentIntPoint**](#TangentIntPoint)
  Returns or sets the conic tangent intersection point.

 ## Method Index
 
    [**GetEndTangentDirectionFlag**](#GetEndTangentDirectionFlag)
  Retrieves the tangent direction orientation at the conic end point.
 
    [**GetIntermedTangent**](#GetIntermedTangent)
  Retrieves the tangent direction at one of the conic intermediate passing points.
 
    [**GetIntermediatePoint**](#GetIntermediatePoint)
  Retrieves one of the conic intermediate passing points.
 
    [**GetIntermediateTangentDirectionFlag**](#GetIntermediateTangentDirectionFlag)
  Retrieves the tangent direction orientation of one of the conic intermediate points.
 
    [**GetStartTangentDirectionFlag**](#GetStartTangentDirectionFlag)
  Retrieves the tangent direction orientation at the conic start point.
 
    [**SetEndTangentDirectionFlag**](#SetEndTangentDirectionFlag)
  Sets the tangent direction orientation at the conic end point.
 
    [**SetIntermediatePoint**](#SetIntermediatePoint)
  Sets one of the conic intermediate passing points.
 
    [**SetIntermediateTangent**](#SetIntermediateTangent)
  Sets the tangent direction at one of the conic intermediate passing points.
 
    [**SetIntermediateTangentDirectionFlag**](#SetIntermediateTangentDirectionFlag)
  Sets the tangent direction orientation of one of the conic intermediate points.
 
    [**SetStartAndEndTangentsPlusConicParameter**](#SetStartAndEndTangentsPlusConicParameter)
  Sets the tangent directions at conic start and end points, and the conic parameter.
 
    [**SetStartAndEndTangentsPlusPassingPoint**](#SetStartAndEndTangentsPlusPassingPoint)
  Sets the tangent directions at conic start and end points, and a passing point.
 
    [**SetStartTangentDirectionFlag**](#SetStartTangentDirectionFlag)
  Sets the tangent direction orientation at the conic start point.
 
    [**SetTangentIntersectPointPlusConicParm**](#SetTangentIntersectPointPlusConicParm)
  Sets the intersection point of the conic tangents to the start and end points, and the conic parameter.
 
    [**SetTangentIntersectPointPlusPassingPoint**](#SetTangentIntersectPointPlusPassingPoint)
  Sets the intersection point of the conic tangents to the start and end points, and a passing point.
 
    [**SetThreeIntermediatePassingPoints**](#SetThreeIntermediatePassingPoints)
  Sets three conic intermediate passing points.
 
    [**SetTwoIntermediatePassingPointsPlusOneTangent**](#SetTwoIntermediatePassingPointsPlusOneTangent)
  Sets two conic intermediate passing points and a tangent at one of the passing points.
 
    [**SwitchEndTangentDirection**](#SwitchEndTangentDirection)
  Inverts the tangent direction orientation at the conic end point.
 
    [**SwitchIntermediateTangentDirection**](#SwitchIntermediateTangentDirection)
  Inverts the tangent direction orientation of one of the conic intermediate points.
 
    [**SwitchStartTangentDirection**](#SwitchStartTangentDirection)
  Inverts the tangent direction orientation at the conic start point.

 ## Properties   

 **Example**:
 
 This example retrieves in `conicParm` the conic parameter  
 of the conic `hybConic`.


 **Example**:
 
 This example retrieves in `conicUserTol` the conic user tolerance  
 of the conic `HybridShapeConic`.


   **See also:** 

 **Example**:
 
 This example retrieves in `endTgt` the tangent direction associated with the end point 
 of the conic `hybConic`.


 **Example**:
 
 This example sets `startTgt` as the tangent direction at the start point 
 of the conic `hybConic`.


 ## Methods   

   **Parameters:**

     oOrientation
      The direction orientation applied to the tangent direction at the conic end point
   **Legal values**: 1 if the tangent direction is used as is, and -1 if it
   is inverted

   Example:  


   **Parameters:**

     iIndexPoint
      An index that designates the passing point to retrieve
   **Legal values**: 1 for the first passing point, and 2 for the second one
 
     oTgtDir
      The retrieved tangent direction at the given passing point

   Example:  


   **Parameters:**

     iIndexPoint
      An index that designates the passing point to retrieve
   **Legal values**: 1 for the first passing point, 2 for the second one, and 3 for the third one 
 
     oEndPoint
      The retrieved passing point

   Example:  


   **Parameters:**

     iIndexPoint
      An index that designates the passing point to retrieve
   **Legal values**: 1 for the first passing point, and 2 for the second one
 
     oOrientation
      The direction orientation applied to the tangent direction at the intermediate passing point
   **Legal values**: 1 if the tangent direction is used as is, and -1 if it
   is inverted

   Example:  


   **Parameters:**

     oOrientation
      The direction orientation applied to the tangent direction at the conic start point
   **Legal values**: 1 if the tangent direction is used as is, and -1 if it
   is inverted

   Example:  


   **Parameters:**

     iOrientation
      The direction orientation to be applied to the tangent direction at the conic end point
   **Legal values**: 1 if the tangent direction is to be used as is, and -1 if it
   must be inverted

   Example:  


   **Parameters:**

     iIndexPoint
      An index that designates the passing point to retrieve
   **Legal values**: 1 for the first passing point, 2 for the second one, and 3 for the third one 
 
     iEndPoint
      The passing point to set.
   
Sub-element(s) supported (see 

 object):  
. 
   Example:  


   **Parameters:**

     iIndexPoint
      An index that designates the passing point where the tangent direction is to be set
   **Legal values**: 1 for the first passing point, and 2 for the second one
 
     iTgtDir
      The direction to set as the tangent direction at the given passing point

   Example:  


   **Parameters:**

     iIndexPoint
      An index that designates the passing point to retrieve
   **Legal values**: 1 for the first passing point, and 2 for the second one
 
     iOrientation
      The direction orientation to be applied to the tangent direction at the intermediate passing point
   **Legal values**: 1 if the tangent direction is to be used as is, and -1 if it
   must be inverted

   Example:  


   **Parameters:**

     iStartTgt
      The tangent direction at the start point
 
     iEndTgt
      The tangent direction at the end point
 
     iConicParam
      The conic parameter
   **Legal values**: p = 0.5 (parabola), 0<=p<=0.5 (ellipse), 0.5<= p <=1.0 (hyperbola)

   Example:  


   **Parameters:**

     iStartTgt
      The tangent direction at the start point.
   
Sub-element(s) supported (see 

 object):  
. 
     iEndTgt
      The tangent direction at the end point
 
     iPassingPt
      A point through which the conic must pass.
   **Legal values**: This point must differ from the start and end points.
 
   Example:  


   **Parameters:**

     iOrientation
      The direction orientation to be applied to the tangent direction at the conic start point
   **Legal values**: 1 if the tangent direction is to be used as is, and -1 if it
   must be inverted

   Example:  


   **Parameters:**

     iTgtInt
      The point intersection of the conic tangents to the start and end point.
   
Sub-element(s) supported (see 

 object):  
.  
     iConicParam
      The conic parameter
   **Legal values**: p = 0.5 (parabola), 0<=p<=0.5 (ellipse), 0.5<= p <=1.0 (hyperbola)
 
   Example:  


   **Parameters:**

     iTgtInt
      The point intersection of the conic tangents to the start and end point.
   
Sub-element(s) supported (see 

 object):  
. 
     iPassingPt
      A point through which the conic must pass.
   **Legal values**: This point must differ from the start and end points.
   
Sub-element(s) supported (see 
 object):  
. 
   Example:  


   **Parameters:**

     iPassPt1
      The first intermediate passing point.
   
Sub-element(s) supported (see 

 object):  
. 
     iPassPt2
      The second intermediate passing point.
   
Sub-element(s) supported (see 
 object):  
. 
     iPassPt3
      The third intermediate passing point.
   
Sub-element(s) supported (see 
 object):  
. 
   Example:  


   **Parameters:**

     iPassPt1
      The first intermediate passing point.
   
Sub-element(s) supported (see 

 object):  
.  
     iPassPt2
      The second intermediate passing point.
   
Sub-element(s) supported (see 
 object):  
. 
     iTgtDir
      The tangent direction at one of the intermediate passing points
 
     iIndexPoint
      An index indicating the passing point to which the tangent direction applies
   **Legal values**: 1 for the first passing point, and 2 for the second one
 
   Example:  


   **Parameters:**

     iIndexPoint
      An index that designates the passing point where the tangent direction is to be inverted
   **Legal values**: 1 for the first passing point, and 2 for the second one

   Example:  
