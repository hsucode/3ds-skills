# HybridShapeCurveSmooth (Object)

*** Represents the hybrid shape curve smoothing operation feature.***  

 **Role**: To access the data of the curve smoothing operation.of the hybrid shape curve parameter object.
 This data includes:
 
 - The curve to smooth 
 - The support (if exist ) 
 - The tangent tolerance value (threshold) 
 - The curvature  tolerance value (threshold) 
 - The info if curvature threshold is activated 
 - The maximum deviation accepted 
 - The info if maxcimum deviation is activated 
 - The fixed points 
 - The fixed segments 
 - The info if topology simplification is activated 
 
 Use the  to create a HybridShapeCurveSmooth object.
---

 ## Property Index
 
    [**CorrectionMode**](#CorrectionMode)
  Returns or sets the correction mode (threshold, point, tangency or curvature) applied to
 the smoothed curve.
 
    [**CurvatureThreshold**](#CurvatureThreshold)
  Returns or sets the CurvatureThreshold.
 
    [**CurvatureThresholdActivity**](#CurvatureThresholdActivity)
  Returns or sets the CurvatureThresholdActivity.
 
    [**CurveToSmooth**](#CurveToSmooth)
  Returns or sets the curve to smooth.
 
    [**EndExtremityContinuity**](#EndExtremityContinuity)
  Returns or sets the continuity condition (curvature, tangency or point) applied to
 the smoothed curve with regard to the input curve at the end extremity of the input curve.
 
    [**MaximumDeviation**](#MaximumDeviation)
  Returns the MaximumDeviation.
 
    [**MaximumDeviationActivity**](#MaximumDeviationActivity)
  Returns or sets the MaximumDeviationActivity.
 
    [**StartExtremityContinuity**](#StartExtremityContinuity)
  Returns or sets the continuity condition (curvature, tangency or point) applied to
 the smoothed curve with regard to the input curve at the start extremity of the input curve.
 
    [**Support**](#Support)
  Returns or sets the support of the curve.
 
    [**TangencyThreshold**](#TangencyThreshold)
  Returns  the TangencyThreshold.
 
    [**TopologySimplificationActivity**](#TopologySimplificationActivity)
  Returns or sets the TopologySimplificationActivity.

 ## Method Index
 
    [**AddFrozenCurveSegment**](#AddFrozenCurveSegment)
  Adds a frozen curve to the hybrid shape curve smooth feature object.
 
    [**AddFrozenPoint**](#AddFrozenPoint)
  Adds a frozen points to the hybrid shape curve smooth feature object.
 
    [**GetFrozenCurveSegment**](#GetFrozenCurveSegment)
  Retrieves the Frozen Curve Segment at specified position in the hybrid shape curve smooth object.
 
    [**GetFrozenCurveSegmentsSize**](#GetFrozenCurveSegmentsSize)
  Returns the number of frozen curve segments in the curve smooth object.
 
    [**GetFrozenPoint**](#GetFrozenPoint)
  Retrieves the Frozen Point at specified position in the hybrid shape curve smooth object.
 
    [**GetFrozenPointsSize**](#GetFrozenPointsSize)
  Returns the number of Frozen Points in the curve smooth object.
 
    [**RemoveAllFrozenCurveSegments**](#RemoveAllFrozenCurveSegments)
  Removes all Frozen Curve Segment of the hybrid shape curve smooth object.
 
    [**RemoveAllFrozenPoints**](#RemoveAllFrozenPoints)
  Removes all Frozen Points of the hybrid shape curve smooth object.
 
    [**RemoveFrozenCurveSegment**](#RemoveFrozenCurveSegment)
  Removes Frozen Curve Segment from the list of Forzen curves in hybrid shape curve smooth object.
 
    [**RemoveFrozenPoint**](#RemoveFrozenPoint)
  Removes Frozen Point from the list of frozen points in hybrid shape curve smooth object.
 
    [**SetMaximumDeviation**](#SetMaximumDeviation)
  Sets the maximum deviation.
 
    [**SetTangencyThreshold**](#SetTangencyThreshold)
  Sets the tangency threshold.

 ## Properties   

 **Example**:
 
 This example retrieves in `oMode` the correction mode
 for the `hybShpCurveSmooth` hybrid shape feature.


 **Example**:
 This example retrieves the CurvatureThreshold of 
 the `hybShpCurveSmooth` in `CurvatureThH`.


 **Example**:
 This example retrieves the CurvatureThresholdActivity of 
 the `hybShpCurveSmooth` in `CurvatureActivity `.


 **Example**:
 This example retrieves the curve to smooth object of 
 the `hybShpCurveSmooth` in `Curve`.


 **Example**:
 
 This example retrieves in `oContinuity` the continuity at the end extremity
 for the `hybShpCurveSmooth` hybrid shape feature.


 **Example**:
 This example retrieves the MaximumDeviation of 
 the `hybShpCurveSmooth` in `MaximumDeviationVal`.


 **Example**:
 This example retrieves the MaximumDeviationActivity of 
 the `hybShpCurveSmooth` in `MaxActivity `.


 **Example**:
 
 This example retrieves in `oContinuity` the continuity at the start extremity
 for the `hybShpCurveSmooth` hybrid shape feature.


 **Example**:
 This example retrieves the support of curve to smooth object of 
 the `hybShpCurveSmooth` in `Support`.


 **Example**:
 This example retrieves the curve to smooth object of 
 the `hybShpCurveSmooth` in `AngleThH`.


 **Example**:
 This example retrieves the TopologySimplificationActivity of 
 the `hybShpCurveSmooth` in `TopSimplifyAct`.


 ## Methods   

   **Parameters:**

     iCurve
   		The curve to be added to the hybrid shape curve smooth feature object.
 
 **Example**:
 
 The following example adds the `iCurve` curve to the 
 `hybShpCurveSmooth` object.


   **Parameters:**

     iPoint
   		The frozen point to be added to the hybrid shape curve smooth feature object.
 
 **Example**:
 
 The following example adds the `iPoint` frozen point to the 
 `hybShpCurveSmooth` object.


   **Parameters:**

     iPos
   		The position of the Frozen Curve Segment to retrieve.
 
 **Example**:
 
 The following example gets the `oCurve` Frozen Curve Segment of the 
 `hybShpCurveSmooth` object at the position `iPos`.


   **Parameters:**

     oSize
        Number of frozen curve segments in the curve smooth.
 
 **Example**:
 
 This example retrieves the number of frozen curve segments.
 in the `hybShpCurveSmooth` hybrid shape curve smooth.


   **Parameters:**

     iPos
   		The position of the Frozen Point to retrieve.
 
 **Example**:
 
 The following example gets the `oPoint` Frozen Point of the 
 `hybShpCurveSmooth` object at the position `iPos`.


   **Parameters:**

     oSize
        Number of Frozen Points in the curve smooth.
 
 **Example**:
 
 This example retrieves the number of Frozen Points.
 in the `hybShpCurveSmooth` hybrid shape curve smooth.


 **Example**:
 
 The following example removes all Frozen Curve Segments of the `hybShpCurveSmooth` object.


 **Example**:
 
 The following example removes all Frozen Points of the `hybShpCurveSmooth` object.


   **Parameters:**

     iCurve
   		The Frozen Curve Segment to remove.
 
 **Example**:
 
 The following example removes the Frozen Curve Segment from the 
 `hybShpCurveSmooth` object.


   **Parameters:**

     iPoint
   		The Frozen Point to remove.
 
 **Example**:
 
 The following example removes the Frozen Point from the 
 `hybShpCurveSmooth` object.


   **Parameters:**

     iMaxDeviation
      The maximium deviation

   **Parameters:**

     iTangencyThreshold
      The tangency threshold

---
