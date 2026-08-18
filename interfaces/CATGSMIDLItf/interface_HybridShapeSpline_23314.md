# HybridShapeSpline (Object)

*** Represents the hybrid shape spline feature object.***  

 **Role**: To access the data of the hybrid shape spline feature object.
 This data includes:
 
 - The support surface
 - The control points
 - The tension at each control point
 - The curvature radius at each control point
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeAffinity object.
 
   **See also:** 

---

 ## Method Index
 
    [**AddPoint**](#AddPoint)
  Add a new point .
 
    [**AddPointWithConstraintExplicit**](#AddPointWithConstraintExplicit)
  Add a new point with explicit tangency and curvature.
 
    [**AddPointWithConstraintFromCurve**](#AddPointWithConstraintFromCurve)
  Add a new point with tangency/curvature from a curve.
 
    [**GetClosure**](#GetClosure)
  Gets whether the curve is closed.
 
    [**GetConstraintType**](#GetConstraintType)
  Returns the ControlPoint type  at the given position.
 
    [**GetCurvatureRadius**](#GetCurvatureRadius)
  Returns the curvature radius value for each point of the spline.
 
    [**GetDirectionInversion**](#GetDirectionInversion)
  Gets the orientation of the tangent direction .
 
    [**GetNbControlPoint**](#GetNbControlPoint)
  Returns the number of control points.
 
    [**GetPoint**](#GetPoint)
  Returns the Point   at the given position.
 
    [**GetPointConstraintExplicit**](#GetPointConstraintExplicit)
  Returns the Constraint of the point at iPos.
 
    [**GetPointConstraintFromCurve**](#GetPointConstraintFromCurve)
  Returns the Constraint of the point at iPos.
 
    [**GetPointPosition**](#GetPointPosition)
  Returns the position of a given point.
 
    [**GetSplineType**](#GetSplineType)
  Gets the spline type.
 
    [**GetSupport**](#GetSupport)
  Gets the support surface.
 
    [**GetTangentNorm**](#GetTangentNorm)
  Returns the tension for each point of the spline.
 
    [**InvertDirection**](#InvertDirection)
  Inverts the orientation of the tangent direction .
 
    [**RemoveAll**](#RemoveAll)
  Removes all elements in the list of points.
 
    [**RemoveControlPoint**](#RemoveControlPoint)
  Removes a point at the given position.
 
    [**RemoveCurvatureRadiusDirection**](#RemoveCurvatureRadiusDirection)
  Removes Curvature Radius  Direction for the given point of the spline.
 
    [**RemoveCurvatureRadiusValue**](#RemoveCurvatureRadiusValue)
  Removes Curvature Radius  Value for the given point of the spline.
 
    [**RemoveSupport**](#RemoveSupport)
  Removes the support surface.
 
    [**RemoveTangentDirection**](#RemoveTangentDirection)
  Removes tangent Direction for the given point of the spline.
 
    [**RemoveTension**](#RemoveTension)
  Removes  the Tension for the given point of the spline.
 
    [**ReplacePointAtPosition**](#ReplacePointAtPosition)
  Replaces a point in the list at the given position.
 
    [**SetClosing**](#SetClosing)
  Activates the closing option of the spline.
 
    [**SetPointAfter**](#SetPointAfter)
  Sets the Point After a given position.
 
    [**SetPointBefore**](#SetPointBefore)
  Sets the Point Before a given position.
 
    [**SetPointConstraintExplicit**](#SetPointConstraintExplicit)
  Sets the Constraint of the point at iPos.
 
    [**SetPointConstraintFromCurve**](#SetPointConstraintFromCurve)
  Sets the Constraint of the point at iPos.
 
    [**SetSplineType**](#SetSplineType)
  Sets the spline type.
 
    [**SetSupport**](#SetSupport)
  Sets the spline support surface.

 ## Methods   

   **Parameters:**

     iPoint
       Point element.

   **Parameters:**

     ipIAPoint
       Point element.
 
     ipIADirTangency
       Tangent direction.
 
     iTangencyNorm
       Tension.
 
     iInverseTangency
       Flag to reverse tangent direction (value can be 1 or -1).
 
     ipIADirCurvature
       Curvature direction.
 
     iCurvatureRadius
       Curvature radius value.

   **Parameters:**

     ipIAPoint
       Point element.
 
     ipIACurveCst
      Curvature direction.
 
     iTangencyNorm
        tension factor for tangency.
 
     iInvertValue
      Orientation for tangent 
 
     iCrvCstType
       Continuity type for Curve Constraint (1=Tangency , 2-= Curvature).

   **Parameters:**

     oClosed
          Closing flag
1 for a closed curve
    0 for an open curve

   **Parameters:**

     iPos
       The poistion of the point to retrieve
 
     oCstType
      Type of Control point (CstType=0 : not defined / CstType=1 : Explicit / CstType=2 : FromCurve)

   **Parameters:**

     iPos
       The position of the point in the spline.
   **Legal values**: first position is 1.
    The position cannot be 0. 
 
     oRadius
      The curvature radius value at this point

   **Parameters:**

     oInvertFlag
         invert flag
    = 1  No Inversion
    = -1 Invert
   
     iPos
         Position of point in spline
                   First Position is 1
                   Position 0 return E_FAIL

   **Parameters:**

     oNbCtrPt
      The number of control points.

   **Parameters:**

     iPos
       The poistion of the point to retrieve
 
     opIAPoint
      Type of Control point (TypeCtrPoint =1 : Explicit / TypeCtrPoint =2 : FromCurve)

   **Parameters:**

     iPos
       The position of the point to retrieve
 
     opIADirTangency
       Tangent direction.
 
     oTangencyNorm
       Tension.
 
     oInverseTangency
       Flag to reverse tangent direction (value can be 1 or -1).
 
     opIADirCurvature
       Curvature direction.
 
     oCurvatureRadius
       Curvature radius value.

   **Parameters:**

     iPos
       The position of the point to retrieve
 
     opIACurveCst
      Curvature direction.
 
     oTangencyNorm
        tension factor for tangency.
 
     oInvertValue
      Orientation for tangent 
 
     oCrvCstType
       Continuity type for Curve Constraint (1=Tangency , 2-= Curvature).

   **Parameters:**

     ipIAPoint
      Point 
 
     oPos
       The position of the point (=0 Point Not in Spline)

   **Parameters:**

     oType
    = 0 : Cubic Type Spline.                = 1 : WilsonFowler Type Spline.

   **Parameters:**

     oSupport
         Supporting surface for spline (if exist)

   **Parameters:**

     iPos
       The position of the point in the spline.
   **Legal values**: first position is 1.
    The position cannot be 0. 
 
     oTension
       The tension at this point

   **Parameters:**

     iPos
         Position of point in spline
                   First Position is 1
                   Position 0 return E_FAIL

   **Parameters:**

     iPos
       The position of the point to remove

   **Parameters:**

     iPos
         Position of point in spline
                   First Position is 1
                   Position 0 return E_FAIL

   **Parameters:**

     iPos
         Position of point in spline
                   First Position is 1
                   Position 0 return E_FAIL

   **Parameters:**

     iPos
         Position of point in spline
                   First Position is 1
                   Position 0 return E_FAIL

   **Parameters:**

     iPos
         Position of point in spline
                   First Position is 1
                   Position 0 return E_FAIL

   **Parameters:**

     oPoint
         Point
   
     iPos
         Replace position

   **Parameters:**

     iClosingType
       The spline closing option

   **Parameters:**

     iPos
       The position reference (0 
     ipIAPoint
      Point

   **Parameters:**

     iPos
       The position reference (1 
     ipIAPoint
      Point

   **Parameters:**

     iPos
       The position of the point to retrieve
 
     ipIADirTangency
       Tangent direction.
 
     iTangencyNorm
       Tension.
 
     iInverseTangency
       Flag to reverse tangent direction (value can be 1 or -1).
 
     ipIADirCurvature
       Curvature direction.
 
     iCurvatureRadius
       Curvature radius value.

   **Parameters:**

     iPos
       The position of the point to retrieve
 
     ipIACurveCst
      Curvature direction.
 
     iTangencyNorm
        tension factor for tangency.
 
     iInvertValue
      Orientation for tangent 
 
     iCrvCstType
       Continuity type for Curve Constraint (1=Tangency , 2-= Curvature).

   **Parameters:**

     iSplineType
       The spline type
   **Legal values**: Cubic spline (0) or WilsonFowler (1)

   **Parameters:**

     iSupport
       The spline support surface.
   
Sub-element(s) supported (see 

 object):  
.

---
