# HybridShapeFactory (Object)

*** Interface to create all kinds of HybridShape objects that may be needed in wireframe and surface design.***  

Note:
   
This interface concern GSD/GSO/DL1 feature creation via VB 
   
      Use of the creation methods requires to have granted license configuration for feature creation
   
      i.e:  
   
      - Bump, Develop,WrapCurve,WrapSurface require GSO license. 
   
      - Unfold,  Develop require DL1 license. 
   
      - Other require GSD license. 
   
Note2:
   
For all methods creating datums AddNew*Datum,
   
the object passed as parameter to create the datum has to be in the current container.
   
Otherwise, an error occurs.---

 ## Method Index
 
    [**AddNew3DCorner**](#AddNew3DCorner)
  Creates a new 3D Corner within the current body.
 
    [**AddNew3DCurveOffset**](#AddNew3DCurveOffset)
  Creates a 3D Curve Offset.
 
    [**AddNewAffinity**](#AddNewAffinity)
  Creates a new Affinity within the current body.
 
    [**AddNewAxisLine**](#AddNewAxisLine)
  Creates a new AxisLine within the current body.
 
    [**AddNewAxisToAxis**](#AddNewAxisToAxis)
  Creates a new axis to axis transformation within the current body.
 
    [**AddNewBlend**](#AddNewBlend)
  Creates a new blend surface within the current body.
 
    [**AddNewBoundary**](#AddNewBoundary)
  Creates a new Boundary within the current body.
 
    [**AddNewBoundaryOfSurface**](#AddNewBoundaryOfSurface)
  Creates a Boundary within the current body.
 
    [**AddNewBump**](#AddNewBump)
  Creates a new Bump within the current body.
 
    [**AddNewCircle2PointsRad**](#AddNewCircle2PointsRad)
  Creates a new Circle passing through 2 points with a radius within the current body.
 
    [**AddNewCircle3Points**](#AddNewCircle3Points)
  Creates a new circle passing through 3 points within the current body.
 
    [**AddNewCircleBitangentPoint**](#AddNewCircleBitangentPoint)
  Creates a new circle tangent to 2 curves and passing through one point within the current body.
 
    [**AddNewCircleBitangentRadius**](#AddNewCircleBitangentRadius)
  Creates a new circle tangent to 2 curves and with a radius within the current body.
 
    [**AddNewCircleCenterAxis**](#AddNewCircleCenterAxis)
  Creates a circle from point and axis.
 
    [**AddNewCircleCenterAxisWithAngles**](#AddNewCircleCenterAxisWithAngles)
  Creates a circle from point and axis.
 
    [**AddNewCircleCenterTangent**](#AddNewCircleCenterTangent)
  Creates a new circle with given center element and tangent curve.
 
    [**AddNewCircleCtrPt**](#AddNewCircleCtrPt)
  Creates a new whole circle defined by its center, a passing point within the current body.
 
    [**AddNewCircleCtrPtWithAngles**](#AddNewCircleCtrPtWithAngles)
  Creates a new circle defined by its center, a passing point and angles within the current body.
 
    [**AddNewCircleCtrRad**](#AddNewCircleCtrRad)
  Creates a new whole circle defined by its center and a radius within the current body.
 
    [**AddNewCircleCtrRadWithAngles**](#AddNewCircleCtrRadWithAngles)
  Creates a new circle defined by its center, a radius and angles within the current body.
 
    [**AddNewCircleDatum**](#AddNewCircleDatum)
  Creates a new datum of circle within the current body.
 
    [**AddNewCircleTritangent**](#AddNewCircleTritangent)
  Creates a new tritangent circle within the current body.
 
    [**AddNewCombine**](#AddNewCombine)
  Creates a new Combine within the current body.
 
    [**AddNewConic**](#AddNewConic)
  Creates a new conic within the current body.
 
    [**AddNewConicalReflectLineWithType**](#AddNewConicalReflectLineWithType)
  Creates a new conical ReflectLine within the current body.
 
    [**AddNewConnect**](#AddNewConnect)
  Creates a new Connect within the current body.
 
    [**AddNewCorner**](#AddNewCorner)
  Creates a new Corner within the current body.
 
    [**AddNewCurveDatum**](#AddNewCurveDatum)
  Creates a new datum of curve within the current body.
 
    [**AddNewCurvePar**](#AddNewCurvePar)
  Creates a new CurvePar within the current body.
 
    [**AddNewCurveSmooth**](#AddNewCurveSmooth)
  Creates a new CurveSmooth within the current body.
 
    [**AddNewCylinder**](#AddNewCylinder)
  Creates a new Cylinder within the current body.
 
    [**AddNewDatums**](#AddNewDatums)
  Creates datums from a multi-domain result feature, one datum is created by object domain.
 
    [**AddNewDevelop**](#AddNewDevelop)
  Creates a new Develop within the current body.
 
    [**AddNewDirection**](#AddNewDirection)
  Creates a new direction specified by an element within the current body.
 
    [**AddNewDirectionByCoord**](#AddNewDirectionByCoord)
  Creates a new Direction specifed by coordinates within the current body.
 
    [**AddNewEmptyRotate**](#AddNewEmptyRotate)
  Creates a new empty Rotate within the current body.
 
    [**AddNewEmptyTranslate**](#AddNewEmptyTranslate)
  Creates a new empty Translate within the current body.
 
    [**AddNewExtract**](#AddNewExtract)
  Creates a new Extract within the current body.
 
    [**AddNewExtractMulti**](#AddNewExtractMulti)
  Creates a new Multiple Extract within the current body.
 
    [**AddNewExtrapolLength**](#AddNewExtrapolLength)
  Creates a new Extrapol (specified by length) within the current body.
 
    [**AddNewExtrapolUntil**](#AddNewExtrapolUntil)
  Creates a new Extrapol (until an element) within the current body.
 
    [**AddNewExtremum**](#AddNewExtremum)
  Creates a new Extremum within the current body.
 
    [**AddNewExtremumPolar**](#AddNewExtremumPolar)
  Creates a new Extremum Polar within the current body.
 
    [**AddNewExtrude**](#AddNewExtrude)
  Creates a new extrude within the current body.
 
    [**AddNewFill**](#AddNewFill)
  Creates a new Fill within the current body.
 
    [**AddNewFilletBiTangent**](#AddNewFilletBiTangent)
  Creates a new a sphere bitangent fillet between two skins.
 
    [**AddNewFilletTriTangent**](#AddNewFilletTriTangent)
  Creates a new a tritangent fillet between three skins.
 
    [**AddNewHealing**](#AddNewHealing)
  Creates a new healing within the current body.
 
    [**AddNewHelix**](#AddNewHelix)
  Creates a new Helix within the current body.
 
    [**AddNewHybridScaling**](#AddNewHybridScaling)
  Creates a new scaling within the current body.
 
    [**AddNewHybridSplit**](#AddNewHybridSplit)
  Creates a new Split within the current body.
 
    [**AddNewHybridTrim**](#AddNewHybridTrim)
  Creates a new Trim within the current body by cutting and joining two elements.
 
    [**AddNewIntegratedLaw**](#AddNewIntegratedLaw)
   Creates Integrated Law.
 
    [**AddNewIntersection**](#AddNewIntersection)
  Creates a new Intersection within the current body.
 
    [**AddNewInverse**](#AddNewInverse)
  Creates a new Inverse within the current body.
 
    [**AddNewJoin**](#AddNewJoin)
  Creates a new Join within the current body.
 
    [**AddNewLawDistProj**](#AddNewLawDistProj)
  Creates a new law within the current body.
 
    [**AddNewLineAngle**](#AddNewLineAngle)
  Creates a new angle line within the current body.
 
    [**AddNewLineBiTangent**](#AddNewLineBiTangent)
  Creates a new bitangent line within the current body.
 
    [**AddNewLineBisecting**](#AddNewLineBisecting)
  Creates a new bisecting line within the current body.
 
    [**AddNewLineBisectingOnSupport**](#AddNewLineBisectingOnSupport)
  Creates a new bisecting line on a support within the current body.
 
    [**AddNewLineBisectingOnSupportWithPoint**](#AddNewLineBisectingOnSupportWithPoint)
  Creates a new bisecting line on a support with a atarting point within the current body.
 
    [**AddNewLineBisectingWithPoint**](#AddNewLineBisectingWithPoint)
  Creates a new bisecting line with a starting point within the current body.
 
    [**AddNewLineDatum**](#AddNewLineDatum)
  Creates a new datum of line within the current body.
 
    [**AddNewLineNormal**](#AddNewLineNormal)
  Creates a new normal line within the current body.
 
    [**AddNewLinePtDir**](#AddNewLinePtDir)
  Creates a new point-direction line within the current body.
 
    [**AddNewLinePtDirOnSupport**](#AddNewLinePtDirOnSupport)
  Creates a new point-direction line within the current body.
 
    [**AddNewLinePtPt**](#AddNewLinePtPt)
  Creates a new point-point line within the current body.
 
    [**AddNewLinePtPtExtended**](#AddNewLinePtPtExtended)
  Creates a new point-point line with extensions within the current body.
 
    [**AddNewLinePtPtOnSupport**](#AddNewLinePtPtOnSupport)
  Creates a new point-point line with support within the current body.
 
    [**AddNewLinePtPtOnSupportExtended**](#AddNewLinePtPtOnSupportExtended)
  Creates a new point-point line with extensions and with support within the current body.
 
    [**AddNewLineTangency**](#AddNewLineTangency)
  Creates a new tangent line within the current body.
 
    [**AddNewLineTangencyOnSupport**](#AddNewLineTangencyOnSupport)
  Creates a new tangent line within the current body.
 
    [**AddNewLoft**](#AddNewLoft)
  Creates a new Loft within the current body.
 
    [**AddNewMidSurface**](#AddNewMidSurface)
  Creates a new MidSurface in Automatic Creation Mode Only.
 
    [**AddNewMidSurfaceWithAutoThreshold**](#AddNewMidSurfaceWithAutoThreshold)
  Creates a new MidSurface in Automatic Creation Mode Only.
 
    [**AddNewNear**](#AddNewNear)
  Creates a new Near within the current body.
 
    [**AddNewOffset**](#AddNewOffset)
  Creates a new offset within the current body.
 
    [**AddNewPlane1Curve**](#AddNewPlane1Curve)
  Creates a new plane passing through one planar curve within the current body.
 
    [**AddNewPlane1Line1Pt**](#AddNewPlane1Line1Pt)
  Creates a new plane passing through 1 line and 1 point within the current body.
 
    [**AddNewPlane2Lines**](#AddNewPlane2Lines)
  Creates a new plane passing through 2 lines within the current body.
 
    [**AddNewPlane3Points**](#AddNewPlane3Points)
  Creates a new plane passing through 3 points within the current body.
 
    [**AddNewPlaneAngle**](#AddNewPlaneAngle)
  Creates a new angle plane within the current body.
 
    [**AddNewPlaneDatum**](#AddNewPlaneDatum)
  Creates a new datum of plane within the current body.
 
    [**AddNewPlaneEquation**](#AddNewPlaneEquation)
  Creates a new equation plane within the current body.
 
    [**AddNewPlaneMean**](#AddNewPlaneMean)
  Creates a new  mean through points plane within the current body.
 
    [**AddNewPlaneNormal**](#AddNewPlaneNormal)
  Creates a new normal plane within the current body.
 
    [**AddNewPlaneOffset**](#AddNewPlaneOffset)
  Creates a new offset plane within the current body.
 
    [**AddNewPlaneOffsetPt**](#AddNewPlaneOffsetPt)
  Creates a new offset trough point plane within the current body.
 
    [**AddNewPlaneTangent**](#AddNewPlaneTangent)
  Creates a new tangent plane within the current body.
 
    [**AddNewPointBetween**](#AddNewPointBetween)
  Creates a new PointBetween within the current body.
 
    [**AddNewPointCenter**](#AddNewPointCenter)
  Creates a new circle center point within the current body.
 
    [**AddNewPointCoord**](#AddNewPointCoord)
  Creates a new point defined by its cartesian coordinates within the current body.
 
    [**AddNewPointCoordWithReference**](#AddNewPointCoordWithReference)
  Creates a new point defined its the cartesian coordinates regarding a reference point.
 
    [**AddNewPointDatum**](#AddNewPointDatum)
  Creates a new datum of point within the current body.
 
    [**AddNewPointOnCurveAlongDirection**](#AddNewPointOnCurveAlongDirection)
  Creates a new point on a curve with a deafult origin point and from a distance along direction.
 
    [**AddNewPointOnCurveFromDistance**](#AddNewPointOnCurveFromDistance)
  Creates a new point on a curve from a distance to an extremity within the current body.
 
    [**AddNewPointOnCurveFromPercent**](#AddNewPointOnCurveFromPercent)
  Creates a new point on a curve from a ratio of distance to an extremity within the current body.
 
    [**AddNewPointOnCurveWithReferenceAlongDirection**](#AddNewPointOnCurveWithReferenceAlongDirection)
  Creates a new point on a curve with a reference point and from a distance along direction.
 
    [**AddNewPointOnCurveWithReferenceFromDistance**](#AddNewPointOnCurveWithReferenceFromDistance)
  Creates a new point on a curve with a reference point and from a distance within the current body.
 
    [**AddNewPointOnCurveWithReferenceFromPercent**](#AddNewPointOnCurveWithReferenceFromPercent)
  Creates a new point on a curve with a reference point and from a ratio of distance within the current body.
 
    [**AddNewPointOnPlane**](#AddNewPointOnPlane)
  Creates a new point on a plane within the current body.
 
    [**AddNewPointOnPlaneWithReference**](#AddNewPointOnPlaneWithReference)
  Creates a new point on a plane with a reference point within the current body.
 
    [**AddNewPointOnSurface**](#AddNewPointOnSurface)
  Creates a new point on a surface within the current body.
 
    [**AddNewPointOnSurfaceWithReference**](#AddNewPointOnSurfaceWithReference)
  Creates a new point on a surface with a reference point within the current body.
 
    [**AddNewPointTangent**](#AddNewPointTangent)
  Creates a new tangent to curve point within the current body.
 
    [**AddNewPolyline**](#AddNewPolyline)
  Creates a new Polyline within the current body.
 
    [**AddNewPositionTransfo**](#AddNewPositionTransfo)
  Creates a new PositionTransfo within the current body.
 
    [**AddNewProject**](#AddNewProject)
  Creates a new Project within the current body.
 
    [**AddNewReflectLine**](#AddNewReflectLine)

    [**AddNewReflectLineWithType**](#AddNewReflectLineWithType)
  Creates a new ReflectLine within the current body.
 
    [**AddNewRevol**](#AddNewRevol)
  Creates a new revolution within the current body.
 
    [**AddNewRotate**](#AddNewRotate)
  Creates a new Rotate within the current body.
 
    [**AddNewSection**](#AddNewSection)
   Creates a new section.
 
    [**AddNewSphere**](#AddNewSphere)
  Creates a new Sphere within the current body.
 
    [**AddNewSpine**](#AddNewSpine)
  Creates a new spine within the current body.
 
    [**AddNewSpiral**](#AddNewSpiral)
  Creates a new Spiral within the current body.
 
    [**AddNewSpline**](#AddNewSpline)
  Creates a new Spline within the current body.
 
    [**AddNewSurfaceDatum**](#AddNewSurfaceDatum)
  Creates a new datum of surface within the current body.
 
    [**AddNewSweepCircle**](#AddNewSweepCircle)
  Creates a new SweepCircle within the current body.
 
    [**AddNewSweepConic**](#AddNewSweepConic)
  Creates a new SweepConic within the current body.
 
    [**AddNewSweepExplicit**](#AddNewSweepExplicit)
  Creates a new SweepExplicit within the current body.
 
    [**AddNewSweepLine**](#AddNewSweepLine)
  Creates a new SweepLine within the current body.
 
    [**AddNewSymmetry**](#AddNewSymmetry)
  Creates a new Symmetry within the current body.
 
    [**AddNewTransfer**](#AddNewTransfer)
  Creates a new Transfer within the current body.
 
    [**AddNewTranslate**](#AddNewTranslate)
  Creates a new Translate within the current body.
 
    [**AddNewUnfold**](#AddNewUnfold)
  Creates a new Unfold within the current body.
 
    [**AddNewVolumeDatum**](#AddNewVolumeDatum)
  Creates a new datum of volume within the current body.
 
    [**AddNewWrapCurve**](#AddNewWrapCurve)
  Creates a new Wrap Curve Surface within the current body.
 
    [**AddNewWrapSurface**](#AddNewWrapSurface)
  Creates a new Wrap Surface within the current body.
 
    [**ChangeFeatureName**](#ChangeFeatureName)
  Set display name for Shape Design Features.
 
    [**DeleteObjectForDatum**](#DeleteObjectForDatum)
  Deletes an object within the current body.
 
    [**GSMVisibility**](#GSMVisibility)
  Set Visibility attribut for Shape Design Features.
 
    [**GetGeometricalFeatureType**](#GetGeometricalFeatureType)
  Returns type of "geometrical" shape Design feature .

 ## Methods   

   **Parameters:**

     iElement1
       First reference curve.
 
     iElement2
       Second reference curve.
 
     iDirection
       Direction.
 
     iRadius
       Radius of the corner.
 
     iOrientation1
       Manage the corner center position.
   Value can be 1 or -1 
 
     iOrientation2
       Manage the corner center position.
   Value can be 1 or -1     
 
     iTrim
       Value can be FALSE or TRUE  

   if TRUE the 2 curves are trimed and asembled with the corner.
 
     oCorner
       Created corner.

   **Parameters:**

     iCurve
         The curve to offset
   
     iDirection
         Offset pulling direction.
   
     iOffsetValue
         Offset Value.
   
     iCornerRadius
         Radius of the 3D corners.
   
     iCornerTension
         Tension of the 3D corners.

   **Returns:** 
    CATIGSM3DCurveOffset_var      created 3DCurveOffset.

   **Parameters:**

     iElement
       point, curve, surface or solid.
   
Sub-element(s) supported (see 

 object):  see 
, 
, 
 and 
. 
     iXRatio
       Ratio of affinity in iX direction. 
 
     iYRatio
       Ratio of affinity in iY direction.
 
     iZRatio
       Ratio of affinity in iZ direction.  
 
     oAffinity
       Created affinity

   **Parameters:**

     iElement
      Circle, Ellipse, Oblong, Sphere, Revolution surface. Axis is computed for this element
 
     oAxisLine
       Created axis line

   **Parameters:**

     iObject
       Point, curve, surface or solid to transform.
 
     iReferenceAxis
      reference axis system
 
     iTargetAxis
      target axis system
 
     oAxisToAxis
       Created axis to axis transformation.

   **Parameters:**

     oBlend
      The Blend object if succeded

   **Parameters:**

     iInitialElement
       the element used to initialise the propagation around the surface   

Sub-element(s) supported (see 

 object):  see 
. 
     iSupport
       the surface used to compute the boundary around it  

Sub-element(s) supported (see 
 object):  see 
. 
     iTypedePropagation
      Propagation type the values are:
     0  for Boundary for all edges
     1  for Boundary propagation for edges on connexe point
     2  for Boundary propagation for edges  tangent at point  breaks
     3  for Boundary not propagation from the current edge
 
     oBoundary
       The computed element

   **Parameters:**

     iSurface
       the feature on which all the boundaries will be computed  
 
     oBoundary
       the whole boundary of the Surface given in first parameter

   **Parameters:**

    :
    iBodyToBump    Body to deform witn a Bump  
 
    :
    oBump    Bump result

   **Parameters:**

     iPoint1
       first passing point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPoint2
       second passing point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iSupport
       support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iGeodesic
       Puts the circle on the surface.
 
     iRadius
       Value specified is considered as radius. To use this value as diameter,
   set DiameterMode using SetDiameterMode method
 
     iOri
       circle orientation.
   Defines the side where circle is computed using the normal direction of line between the 2 passing points.
 
     oCircle
      The Circle object if succeded

   **Parameters:**

     iPoint1
       first passing point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPoint2
       second passing point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iPoint3
       third passing point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oCircle
      Created circle

   **Parameters:**

     iCurve1
       first curve to which the circle will be tangent.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iCurve2
       second curve to which the circle will be tangent.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iPoint
       passing point. This point must lie on second curve.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iSupport
       support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iOri1
       first curve orientation for circle computation.
 
     iOri2
       second curve orientation for circle computation.
 
     oCircle
      Created circle

   **Parameters:**

     iCurve1
       first curve to which the circle will be tangent.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iCurve2
       second curve to which the circle will be tangent.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iSupport
       support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iRadius
       Value specified is considered as radius. To use this value as diameter,
   set DiameterMode using SetDiameterMode method
 
     iOri1
       first curve orientation for circle computation.
 
     iOri2
       second curve orientation for circle computation.
 
     oCircle
      Created circle

   **Parameters:**

     iAxis
      Axis of plane in which circle is lying
 
     iPoint
       Point used for center computation. It will be the center if ProjectionMode
   is False. If ProjectionMode = True, this point will be projected on to axis/line
 
     iValue
       Value specified is considered as radius. To use this value as diameter,
   set DiameterMode property
 
     iProjection
       Sets Projection Mode. ProjectionMode = TRUE implies point will be projected on to axis/line,
   ProjectionMode = FALSE implies that point will be center of the circle. 
 
     oCircle
      Created circle

   **Parameters:**

     iAxis
      Axis of plane in which circle is lying
   
Sub-element(s) supported (see 

 object):  
     iPoint
       Point used for center computation. It will be the center if ProjectionMode
   is False. If ProjectionMode = True, this point will be projected on to axis/line
   
Sub-element(s) supported (see 
 object):  
     iValue
       Value specified is considered as radius. To use this value as diameter,
   set DiameterMode property
 
     iProjection
       Sets Projection Mode. ProjectionMode = TRUE implies point will be projected on to axis/line,
   ProjectionMode = FALSE implies that point will be center of the circle. 
 
     iStartAngle
       start angle
 
     iEndAngle
       end angle
 
     oCircle
      Created circle

   **Parameters:**

     iCenterElem
       Can be either curve or point.
 
     iTangentCurve
       Curve to which the circle will be tangent.
 
     iSupport
       support surface or plane.
 
     iRadius
       circle radius, valid only if center element is curve. Value specified is considered as radius. 
   To use this value as diameter, set DiameterMode using SetDiameterMode method
 
     oCircle
      Created circle

   **Parameters:**

     iCenter
       circle center.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iCrossingPoint
       passing point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iSupport
       support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iGeodesic
       Puts the circle on the surface.
 
     oCircle
      CreatedCircle

   **Parameters:**

     iCenter
       circle center.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iCrossingPoint
       passing point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iSupport
       support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iGeodesic
       Puts the circle on the surface.
 
     iStartAngle
       start angle
 
     iEndAngle
       end angle
 
     oCircle
      Created circle

   **Parameters:**

     iCenter
       circle center.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iSupport
       support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iGeodesic
       Puts the circle on the surface.
 
     iRadius
       Value specified is considered as radius. To use this value as diameter,
   set DiameterMode using SetDiameterMode method
 
     oCircle
      Created circle

   **Parameters:**

     iCenter
       circle center.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iSupport
       support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iGeodesic
       Puts the circle on the surface.
 
     iRadius
       Value specified is considered as radius. To use this value as diameter,
   set DiameterMode using SetDiameterMode method
 
     iStartAngle
       start angle
 
     iEndAngle
       end angle
 
     oCircle
      Created circle

   **Parameters:**

     iObject
       The object whose topological body will be duplicated and put into created datum
 
     oCircle
      Created datum
 Note2: the object passed as parameter to create the datum has to be in the current container.
 Otherwise, an error occurs.

   **Parameters:**

     iCurve1
       first curve to which the circle will be tangent.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iCurve2
       second curve to which the circle will be tangent.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iCurve3
       third curve to which the circle will be tangent.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iSupport
       support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iOri1
       first curve orientation for circle computation.
 
     iOri2
       second curve orientation for circle computation.
 
     iOri3
       third curve orientation for circle computation.
 
     oCircle
      Created circle

   **Parameters:**

     iFirstCurve
      First curve to combine  

Sub-element(s) supported (see 

 object):  see 
 and 
.   
     iSecondCurve
       Second curve to combine  

Sub-element(s) supported (see 
 object):  see 
 and 
.   
     iNearestSolution
       If more than one solution, to choose the nearest solution of the first curve  
 
     oCombine
      The combine object if succeded

   **Parameters:**

     iSupport
         The conic support (always a plane).
   
Sub-element(s) supported (see 

 object):  see 
.   
     iStartingPoint
         Starting Point.
   
Sub-element(s) supported (see 
 object):  see 
.   
     iEndPoint
         End Point  

Sub-element(s) supported (see 
 object):  see 
. 
     oConic
      The Conic object if succeded

   **Parameters:**

     iSupport
       Support surface.
 
     iOrigin
       Origin point.
 
     iAngle
       Angle of the reflectline.
 
     iOrientationSupport
       Manage the angle used to compute the reflectline.
   Value can be 1 or -1 
 
     iType
       Manage the type used to compute the reflectline.
   Value can be 0 or 1
   Returns or sets whether the reflectline curve is or should be created with the normal
   to the support or the tangent plane to the support.
   **Role**: The TypeSolution indicates whether the created reflectline curve
   is compute with the angle between the normale to the support and the direction 
   or with the angle between the tangent plane to the support and the direction..
   **Legal values**: 0 for the normal and 1 for the tangent plane.
 
     oReflectLine
       Created conical reflectline.

   **Parameters:**

     iCurve1
       First curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
.   
     iPoint1
       First point (lying on the first curve)  

Sub-element(s) supported (see 
 object):  see 
.   
     iOrient1
       Orientation on the first curve  
 
     iContinuity1
       Continuity on first curve  
 
     iTension1
       Tension on first curve    
 
     iCurve2
       Second curve.
   
Sub-element(s) supported (see 
 object):  see 
 and 
.   
     iPoint2
       Second point (lying on the second curve)  

Sub-element(s) supported (see 
 object):  see 
.   
     iOrient2
       Orientation on the second curve  
 
     iContinuity2
       Continuity on second curve  
 
     iTension2
       Tension on second curve  
 
     iTrim
       Trim the two curves with the connect  
 
     oConnect
       The connect object

   **Parameters:**

     iElement1
       First reference curve.
   
Sub-element(s) supported (see 

 object):  see 
, 
 and 
. 
     iElement2
       Second reference curve.
   
Sub-element(s) supported (see 
 object):  see 
, 
 and 
. 
     iSupport
       Support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iRadius
       Radius of the corner.
 
     iOrientation1
       Manage the corner center position.
   Value can be 1 or -1 
 
     iOrientation2
       Manage the corner center position.
   Value can be 1 or -1     
 
     iTrim
       Value can be FALSE or TRUE  

   if TRUE the 2 curves are trimed and asembled with the corner.
 
     oCorner
       Created corner.

   **Parameters:**

     iObject
       The object whose topological body will be duplicated and put into created datum
 
     oCurve
      Created curve
 Note2: the object passed as parameter to create the datum has to be in the current container.
 Otherwise, an error occurs.

   **Parameters:**

     iCurve
       Reference curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
.   
     iSupport
       Support on which the curve is lying on  

Sub-element(s) supported (see 
 object):  see 
.   
     iDistance
       Distance value  
 
     iInvertDirection
       Orientation
 
     iGeodesic
       Geodesic mode    
 
     oCurvePar
       Parallel curve

   **Parameters:**

     iCurve
       Reference curve to be smoothened   
 
     oCurveSmooth
       Smoothened curve

   **Parameters:**

     iCenter
       Center of the Cylinder - Can be Point or Vertex.
   
Sub-element(s) supported (see 

 object):  
     iRadius
       Radius of Cylinder.
 
     iFirstLength
       Length of Cylinder in the given direction.
 
     iSecondLength
       Length of Cylinder in the opposite direction.
 
     iDirection
       Direction of extrusion for Cylinder.
 
     oCylinderObject
      Created CylinderObjct.

   **Parameters:**

     iElem
      Reference element 
 
     oArrayOfDatum
      List of datum objects , one datum is created per omain 
   
 Level of availability = V5R14 
 
 **Example**:
 
 This example converts a hybrid shape object in as much as datums that the original 
 hybrid shape features contains of domain 


   **Parameters:**

     iMode
       Develop method.
 
     iToDevelop
       Wire to be developed.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iSupport
       Revolution support surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oExt
       Created developed wire.

   **Parameters:**

     iElement
      Line or plane specifying the direction.
                        In case of plane, the plane normal vector is the direction  

Sub-element(s) supported (see 

 object):  see 
, 
 and 
. 
     oDirection
       Created direction.

   **Parameters:**

     iX
       X component
 
     iY
       Y component
 
     iZ
       Z component
 
     oDirection
       Created direction

   **Parameters:**

     iElement
       Initial element used to start the extraction  

Sub-element(s) supported (see 

 object):  see 
.  
     oExt
       The extracted object

   **Parameters:**

     iElement
       Initial element used to start the extraction  

Sub-element(s) supported (see 

 object):  see 
.  
     oExt
       The extracted object

   **Parameters:**

     iBoundary
       Boundary point of curve to extrapolate or boundary curve of surface to extrapolate.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iToExtrapol
       Curve or surface to extrapolate.
   
Sub-element(s) supported (see 
 object):  see 
, 
 and 
. 
     iLength
       Extrapolation length.
 
     oExtrapol
      Created Extrapolation.

   **Parameters:**

     iBoundary
       Boundary point of curve to extrapolate or boundary curve of surface to extrapolate.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iToExtrapol
       Curve or surface to extrapolate.
   
Sub-element(s) supported (see 
 object):  see 
, 
 and 
. 
     iUntil
       Extrapolation limit surface.
 
     oExtrapol
      Created Extrapolation.

   **Parameters:**

     iObjet
       Element onto extremum is computed  

Sub-element(s) supported (see 

 object):  see 
, 
 and 
. 
     iDir
       Extremum direction
 
     iMinMax
                            Maximum (GSMMax) or Minimum (GSMMin)
 
     oExt
       The extremum object if succeded

   **Parameters:**

     iType
       Type of extremum polar 0-Min Radius 1-Max Radius 2- Min Angle 3- Maximum Angle
 
     ipIAContour
       Extremum Polar Contour. It should be non convex
 
     opIAExtPolar
       The extremum polar object if succeded

   **Parameters:**

     iObjectToExtrude
       Object to be extruded (point, line ,curve,or face)  

Sub-element(s) supported (see 

 object):  see 
.   
     iOffsetDebut
       Length value   
 
     iOffsetFin
       Length value 
                       ( iOffsetFin has to be larger than iOffsetDebut) 
 
     iDirection
       Extrusion direction  
 
     oExtrudeObject
       Extruded result

   **Parameters:**

     oFill
       Fill object

   **Parameters:**

     iElement1
       First support of fillet. 
   
Sub-element(s) supported (see 

 object):  see 
.  
     iElement2
       Second support of fillet.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iRadius
       Radius of the fillet.
 
     iOrientation1
       Manage the fillet center position.
 
     iOrientation2
       Manage the fillet center position. 
 
     iSupportsTrimMode
       The 2 supports can be trimmed and assembled with the fillet.
   Value can be 0 (No trim ) or 1 (Trim)
 
     iRibbonRelimitationMode
       Manage the relimition of fillet extremities.
   Value can be : 0 (Smooth), 1 (Straight), 2 (Maximum) or 3 (Minimum)
 
     oFillet
      Created fillet.

   **Parameters:**

     iElement1
       First support of fillet. 
   
Sub-element(s) supported (see 

 object):  see 
.  
     iElement2
       Second support of fillet.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iRemoveElem
       Support to remove of fillet.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iOrientation1
       Manage the fillet center position.
 
     iOrientation2
       Manage the fillet center position. 
 
     iRemoveOrientation
       Manage the fillet center position. 
 
     iSupportsTrimMode
       The 2 supports can be trimmed and assembled with the fillet.
   Value can be 0 (No trim ) or 1 (Trim)
 
     iRibbonRelimitationMode
       Manage the relimition of fillet extremities.
   Value can be : 0 (Smooth), 1 (Straight), 2 (Maximum) or 3 (Minimum)
 
     oFillet
      Created fillet.

   **Parameters:**

     iBodyToHeal
       The body to heal  
 
     oHealing
       The created healing

   **Parameters:**

     iAxis
         The helix axis (always a line).
   
Sub-element(s) supported (see 

 object):  see 
 and 
.   
     iInvertAxis
      
     iStartingPoint
         Starting Point.
   
Sub-element(s) supported (see 
 object):  see 
.   
     iPitch
         Pitch.
   
     iHeight
         Helix height.
   
     iClockwiseRevolution
         Revolutions are clockwise if TRUE, counterclockwise if FALSE.
   
     iStartingAngle
         Starting angle from starting point measured on the helix itself.
      If no starting angle is wanted, set it to 0.0.
   
     iTaperAngle
         0 <= Taper Angle < Pi/2
      If no taper angle is wanted, set it to 0.0 (constant helix radius).
   
     iTaperOutward
         Helix radius increases if TRUE, decreases if FALSE.
 
     oHelix
      The Helix object if succeded

   **Parameters:**

     iElemToScale
       Point, curve, surface or solid to transform.
   
Sub-element(s) supported (see 

 object):  see 
, 
, 
 and 
. 
     iCenter
       Reference point or reference plane.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iRatio
       Scaling ratio.
 
     oScaling
       Created scaling.

   **Parameters:**

     iElement1
       The feature to cut (curve or surface).
   
Sub-element(s) supported (see 

 object):  see 
, 
 and 
. 
     iElement2
       The cutting feature (point, curve, surface).
   
Sub-element(s) supported (see 
 object):  see 
, 
, 
 and 
. 
     iOrientation
       Manage the kept side of the feature to cut (value can be 1 or -1)
 
     oSplit
       Created split

   **Parameters:**

     iElement1
       The feature to trim (curve or surface).
 
     iOrientation1
       Manage the kept side of iElement1  (value can be 1 or -1).
 
     iElement2
       The second feature to trim (curve or surface).
 
     iOrientation2
       Manage the kept side of iElement2  (value can be 1 or -1).
 
     oTrim
       Created trim.

   **Parameters:**

     iType
          Type of law = 0 : None
	                 = 1 : Constant
                   = 2 : Linear
                   = 3 : SType
                   = 4 : Advanced
                   = 5 : Implicit

   **Parameters:**

     iObject1
       First element ( line, curve, plane, surface.
   
Sub-element(s) supported (see 

 object):  see 
,  
 and 
.  
     iObject2
       Second element ( line , curve, plane, surface.
   
Sub-element(s) supported (see 
 object):  see 
,  
 and 
. 
     oIntersection
       Intersection

   **Parameters:**

     iElement
       The objet to inverse
 
     iInverse
       the type of inversion (see CATGSMOrientation.h) 
     1  for no inversion 
    -1  for inversion
 
     oInv
       The inverted object

   **Parameters:**

     iElement1
       First element to join ( curve or surface.
   
Sub-element(s) supported (see 

 object):  see 
, 
 and 
.   
     iElement2
       Second element to join ( same type of the first element)  

Sub-element(s) supported (see 
 object):  see 
, 
 and 
.  
     oExt
       Join result
                       The default value used to join element is 0.001mm

   **Parameters:**

     iReference
      Reference line of the law.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iDefinition
       Definition curve of the law.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     oLaw
      The Law object if succeded

   **Parameters:**

     iCurve
       Reference curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iSurface
       Reference surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iPoint
       reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iGeodesic
       Puts the line on the surface
 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iAngle
       angle to reference curve
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.
 
     oLine
       Created line

   **Parameters:**

     iCurve1
       First tangency curve lying on the support surface.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iCurve2
      Second tangency element (point, curve) lying on the support surface.
   
Sub-element(s) supported (see 
 object):  see 
, 
 and 
. 
     iSupport
      The support surface of the two elements.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oLine
       Created line

   **Parameters:**

     iLine1
       First line.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iLine2
       Second line.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.
 
     oLine
       Created line

   **Parameters:**

     iLine1
       First line.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iLine2
       Second line.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iSurface
       Reference surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.
 
     oLine
       Created line

   **Parameters:**

     iLine1
       First line.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iLine2
       Second line.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iRefPoint
       Starting point of the bisecting line.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iSurface
       Reference surface.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.
 
     oLine
       Created line

   **Parameters:**

     iLine1
       First line.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iLine2
       Second line.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     iRefPoint
       Starting point of the bisecting line.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.
 
     oLine
       Created line

   **Parameters:**

     iObject
       The object whose topological body will be duplicated and put into created datum
 
     oLine
      Created datum
 Note2: the object passed as parameter to create the datum has to be in the current container.
 Otherwise, an error occurs.

   **Parameters:**

     iSurface
       Reference surface.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPoint
       Reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.
 
     oLine
       Created line

   **Parameters:**

     iPt
       reference point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iDirection
       Direction
 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.

     oLine
       Created line

   **Parameters:**

     iPt
       reference point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iDirection
       Direction
 
     iSupport
      Support element (surface or plane)  

Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.

     oLine
       Created line

   **Parameters:**

     iPtOrigine
       Origin point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPtExtremite
       Extremity point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oLine
       Created line

   **Parameters:**

     iPtOrigine
       Origin point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPtExtremite
       Extremity point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     oLine
       Created line

   **Parameters:**

     iPtOrigine
       Origin point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPtExtremite
       Extremity point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iSupport
      Support element (surface or plane)  

Sub-element(s) supported (see 
 object):  see 
. 
     oLine
       Created line

   **Parameters:**

     iPtOrigine
       Origin point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPtExtremite
       Extremity point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iSupport
      Support element (surface or plane)  

Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     oLine
       Created line

   **Parameters:**

     iCurve
       Reference curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iPoint
       Reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.

     oLine
       Created line

   **Parameters:**

     iCurve
       Reference curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iPoint
       Reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iSupport
      Support element (surface or plane)  

Sub-element(s) supported (see 
 object):  see 
. 
     iBeginOffset
       start offset
 
     iEndOffset
       end offset
 
     iOrientation
       Orientation allows to reverse the line direction from the reference point.
   For a line of L length, it is the same as creating this line with -L length.
 
     oLine
       Created line

   **Parameters:**

     oExt
       CATIAHybridShapeLoft created

   **Parameters:**

     iSupport
       support Body
 
     iCreationMode
       Creation Mode (Only Automatic Accepted)
 
     iThreshold
       Threshold Thickness

   **Returns:** 
    oMidSurface    Created MidSurface

   **Parameters:**

     iSupport
       support Body
 
     iCreationMode
       Creation Mode (Only Automatic Accepted)
 
     iThreshold
       Threshold Thickness
 
     iAutoThicknessThreshold
     Automatic Thickness Threshold

   **Returns:** 
    oMidSurface    Created MidSurface

   **Parameters:**

     iMultiElement
       Non connex element (point,curve,surface.
   
Sub-element(s) supported (see 

 object):  see 
, 
, 
 and 
. 
     iReferenceElement
       Reference element  

Sub-element(s) supported (see 
 object):  see 
, 
, 
 and 
.   
     oNear
       The result is the connex component that is the nearest from the reference element

   **Parameters:**

     iObjectToOffset
       Surface to offset.
   
Sub-element(s) supported (see 

 object):  see 
.   
     iOffset
       Offset value  
 
     iOrientation
       Offset orientation
 
     iPrecision
       This variable is no longer in use and any change in it's value does not impact the output.
 
     oOffsetObject
       Offset Surface

   **Parameters:**

     iPlanarCurve
       passing curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     oPlane
       Created plane

   **Parameters:**

     iLn
       passing line.
   
Sub-element(s) supported (see 

 object):  see 
, 
 and 
. 
     iPt
       passing point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oPlane
       Created plane

   **Parameters:**

     iLn1
       first passing line.
   
Sub-element(s) supported (see 

 object):  see 
, 
 and 
. 
     iLn2
       second passing line.
   
Sub-element(s) supported (see 
 object):  see 
, 
 and 
. 
     oPlane
       Created line

   **Parameters:**

     iPt1
       first passing point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPt2
       second passing point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iPt3
       third passing point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oPlane
       Created plane

   **Parameters:**

     iPlane
       reference plane  

Sub-element(s) supported (see 

 object):  see 
. 
     iRevolAxis
       rotation axis  

Sub-element(s) supported (see 
 object):  see 
, 
 and 
. 
     iAngle
       angle
 
     iOrientation
       Orientation to reverse the plane from the reference plane.
 
     oPlane
       Created plane

   **Parameters:**

     iObject
       The object whose topological body will be duplicated and put into created datum
 
     oPlane
      Created datum
 Note2: the object passed as parameter to create the datum has to be in the current container.
 Otherwise, an error occurs.

   **Parameters:**

     iA_Coeff
       A coefficient
 
     iB_Coeff
       B coefficient
 
     iC_Coeff
       C coefficient
 
     iD_Coeff
       D coefficient
 
     oPlane
       Created plane

   **Parameters:**

     oIListOfPoints
       list of passing points
   Warning : Input and Output parameter for CATScript applications, procedural type
 
     iNbPoint
       Number of points
 
     oPlane
       Created plane

   **Parameters:**

     iCurve
       Reference curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iPt
       Reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oPlane
       Created plane

   **Parameters:**

     iPlane
       reference plane  

Sub-element(s) supported (see 

 object):  see 
. 
     iOffset
       offset value
 
     iOrientation
       Orientation to reverse the plane from the reference plane. 
 
     oPlane
       Created plane

   **Parameters:**

     iPlane
       reference plane  

Sub-element(s) supported (see 

 object):  see 
. 
     iPt
       Reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oPlane
       Created plane

   **Parameters:**

     iSurface
       reference surface.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPt
       reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     oPlane
       Created plane

   **Parameters:**

     iPoint1
      Reference point to compute the barycenter.
   
Sub-element(s) supported (see 

 object):  see 
.   
     iPoint2
      Second point.
   
Sub-element(s) supported (see 
 object):  see 
.   
     iRatio
       barycenter parameter  
 
     iOrientation
       To compute the barycenter of the segment [Pt1 - Pt2]  
 
     oPoint
       PointBetween if succeded

   **Parameters:**

     iCurve
       Reference circle  

Sub-element(s) supported (see 

 object):  see 
. 
     oPoint
       Created point

   **Parameters:**

     iX
                           X coordinate for the point
 
     iY
                           Y coordinate for the point
 
     iZ
                           Z coordinate for the point
 
     oPoint
       Created point

   **Parameters:**

     iX
                           X coordinate for the point
 
     iY
                           Y coordinate for the point
 
     iZ
                           Z coordinate for the point
 
     iPt
   						Reference point.
   
Sub-element(s) supported (see 

 object):  see 
. 
     oPoint
       Created point

   **Parameters:**

     iObject
       The object whose topological body will be duplicated and put into created datum
 
     oPoint
       Created datum
 Note2: the object passed as parameter to create the datum has to be in the current container.
 Otherwise, an error occurs.

   **Parameters:**

     iCrv
       support curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iLong
       distance to default origin point.(origin of acurrent axis system)
 
     iOrientation
       Orientation = TRUE means that distance is measured in the other orientation of
   the curve.
 
     iDirection
       Direction = The distance at which point is created is measured in this direction.
 
     oPoint
       Created point

   **Parameters:**

     iCrv
       support curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iLong
       distance to extremity
 
     iOrientation
       Orientation = TRUE means that distance is measured in the other orientation of
   the curve and from the other extremity.
 
     oPoint
       Created point

   **Parameters:**

     iCrv
       support curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iLong
       Ratio of curve length
 
     iOrientation
       Orientation = TRUE means that ratio is measured in the other orientation of
   the curve and from the other extremity.
 
     oPoint
       Created point

   **Parameters:**

     iCrv
       support curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iPt
       reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iLong
       distance (length) to reference point
 
     iOrientation
       Orientation = TRUE means that distance is measured in the other orientation of the curve
 
     iDirection
       Direction = The distance at which point is created is measured in this direction.
 
     oPoint
       Created point

   **Parameters:**

     iCrv
       support curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iPt
       reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iLong
       distance (length) to reference point
 
     iOrientation
       Orientation = TRUE means that distance is measured in the other orientation of the curve
 
     oPoint
       Created point

   **Parameters:**

     iCrv
       Support curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iPt
       reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iLong
       Ratio of curve length
 
     iOrientation
       Orientation = TRUE means that ratio is measured in the other orientation of the curve
 
     oPoint
       Created point

   **Parameters:**

     iPlane
       Support plane   

Sub-element(s) supported (see 

 object):  see 
. 
     iX
       X cartesian coordinates in the plane.
 
     iY
       Y cartesian coordinates in the plane.
 
     oPoint
       Created point

   **Parameters:**

     iPlane
       Support plane  

Sub-element(s) supported (see 

 object):  see 
. 
     iPt
       Reference plane  

Sub-element(s) supported (see 
 object):  see 
. 
     iX
      X cartesian coordinates in the plane.
 
     iY
       Y cartesian coordinates in the plane.
 
     oPoint
       Created point

   **Parameters:**

     iSurface
       Support surface.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iDirection
       Direction from the reference point in which the point is computed.
 
     iX
       geodesic length to reference point
 
     oPoint
       Created point

   **Parameters:**

     iSurface
       Support surface.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iPt
       reference point.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iDirection
       Direction from the reference point in which the point is computed.
 
     iX
       geodesic length to reference point
 
     oPoint
       Created point

   **Parameters:**

     iCurve
       Reference curve.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iDirection
       Direction in which tangent points are computed
 
     oPoint
       Created point

   **Parameters:**

     oPolyline
      The Polyline object if succeded

   **Parameters:**

     iMode
       Positioning mode.
 
     oExt
       Created positioning transformation (i.e. positioned wire / profile).

   **Parameters:**

     iElement
       Element to project (point, curve).
   
Sub-element(s) supported (see 

 object):  see 
, 
 and 
. 
     iSupport
       Curve or surface support for projection.  
   
Sub-element(s) supported (see 
 object):  see 
, 
 and 
.   
     oProjection
       Created projection

   **Deprecated:** 
     V5R17 CATIAHybridShapeFactory#AddNewReflectLineWithType
 Creates a new ReflectLine within the current body.
   
 Create a reflectline curve on a support surface along a direction with an angle. 
 
   **Parameters:**

     iSupport
       Support surface.
   
Sub-element(s) supported (see 

 object):  see 
. 
     iAngle
       Angle of the reflectline.
 
     iOrientationSupport
       Manage the angle used to compute the reflectline.
   Value can be 1 or -1 
 
     iOrientationDirection
       Manage the angle used to compute the reflectline.
   Value can be 1 or -1     
 
     oReflectLine
       Created reflectline.

   **Parameters:**

     iSupport
       Support surface.
 
     iAngle
       Angle of the reflectline.
 
     iOrientationSupport
       Manage the angle used to compute the reflectline.
   Value can be 1 or -1 
 
     iOrientationDirection
       Manage the angle used to compute the reflectline.
   Value can be 1 or -1     
 
     iType
       Manage the type used to compute the reflectline.
   Value can be 0 or 1
   Returns or sets whether the reflectline curve is or should be created with the normal
   to the support or the tangent plane to the support.
   **Role**: The TypeSolution indicates whether the created reflectline curve
   is compute with the angle between the normale to the support and the direction 
   or with the angle between the tangent plane to the support and the direction..
   **Legal values**: 0 for the normal and 1 for the tangent plane.
 
     oReflectLine
       Created reflectline.

   **Parameters:**

     iObjectToExtrude
       Profile to be revolved  

Sub-element(s) supported (see 

 object):  see 
, 
, 
 and 
.   
     iOffsetDebut
       Angle value  
 
     iOffsetFin
       Angle value  
 
     iAxis
       Revolution axis ( line that has to be in the profil plane  

Sub-element(s) supported (see 
 object):  see 
, 
 and 
. 
     oRevolObject
       Revolved result

   **Parameters:**

     iToRotate
       point, curve, surface or solid to transform.
   
Sub-element(s) supported (see 

 object):  see 
, 
, 
 and 
. 
     iAxis
       Rotation axis.
   
Sub-element(s) supported (see 
 object):  see 
. 
     iAngle
       Rotation angle.
 
     oRotate
      Created rotation.

   **Parameters:**

     oSection
        Created Section 

   **Parameters:**

     iCenter
       Sphere center.
   
Sub-element(s) supported (see 

 object):  see 
.   
     iAxis
       Sphere axis
 
     iRadius
       Radius
 
     iBeginParallelAngle
       Angle value  
 
     iEndParallelAngle
       Angle value  
 
     iBeginMeridianAngle
       Angle value  
 
     iEndMeridianAngle
       Angle value  
 
     oSphereObject
       Sphere result

   **Parameters:**

     oExt
       CATIAHybridShapeSpine created

   **Parameters:**

     iType
          Spiral is defined by AngleRadius, AnglePitch or PitchRadius.
   
     iSupport
         Spiral planar support.
   
     iCenterPoint
         Center point.
   
     iAxis
         Axis.
   
     iStartingRadius
         Defines the starting point: distance from the center point on the axis.
   
     iClockwiseRevolution
         Revolutions are clockwise if TRUE, counterclockwise if FALSE.
 
     oSpiral
      The Spiral object if succeded

   **Parameters:**

     oSpline
       Created spline.

   **Parameters:**

     iObject
       The object whose topological body will be duplicated and put into created datum
 
     oSurface
      Created surface
 Note2: the object passed as parameter to create the datum has to be in the current container.
 Otherwise, an error occurs.

   **Parameters:**

     iGuide1
       First guide or center curve.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     oExt
       Created swept surface.

   **Parameters:**

     iGuide1
       First guide curve.
 
     opIASweepConic
       Created swept surface.

   **Parameters:**

     iProfile
       Profile.
   
Sub-element(s) supported (see 

 object):  see 
 and 
. 
     iGuide
       First guide curve.
   
Sub-element(s) supported (see 
 object):  see 
 and 
. 
     oExt
       Created swept surface.

   **Parameters:**

     iGuide1
       First guide curve.
 
     oExt
       Created swept surface.

   **Parameters:**

     iObject
       Point, curve, surface or solid to transform.
   
Sub-element(s) supported (see 

 object):  see 
, 
, 
 and 
. 
     iReference
       Point, line or reference plane.
   
Sub-element(s) supported (see 
 object):  see 
, 
 and 
. 
     oSymmetry
       Created symmetry.

   **Parameters:**

     iElementToTransfer
   	The element to transfer
 
     iTypeOfTransfer
   	The type of transfer
 
     oExt
       Created Transfer operation.

   **Parameters:**

     iElement
       Point, curve, surface or solid to translate. 
 
     iDirection
       Translation direction.
 
     iDistance
      Translation Distance. 
 
     oTranslate
       Created translation
 
     oTranslate
        Created Translate (Empty feature)
   
 Note: Then translate mode and inputs has to be initialized

   **See also:** 

   **Parameters:**

     oExt
       Created unfold operation.

   **Parameters:**

     iObject
       The object whose topological body will be duplicated and put into created datum
 
     oVolume
      Created Volume
 Note2: the object passed as parameter to create the datum has to be in the current container.
 Otherwise, an error occurs.

   **Parameters:**

     oWrapCurve
      The Wrap Curve object if succeded

   **Parameters:**

    :
    iBodyToDeform    Body to deform with a  Wrap Surface
 
     oWrapSurface
      The Wrap Surface object if succeded

   **Parameters:**

     iElem
          Element to rename 
   
     Name
          User name

   **Parameters:**

     iObject
       Object to delete

   **Parameters:**

     iElem
          Element to show/NoShow 
   
     Show
          = 0 NoShow , 1= Show

   **Parameters:**

     iElem
      Reference element  
 
     oType
        Type of feature 
   = 0 , Unknown 
   = 1 , Point 
   = 2 , Curve 
   = 3 , Line 
   = 4 , Circle 
   = 5 , Surface 
   = 6 , Plane 
   = 7 , Solid, Volume 
   
 Level of availability = V5R14

---
