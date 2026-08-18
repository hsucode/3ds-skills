# HybridShapeWrapCurve (Object)

*** Represents the hybrid shape wrap curve surface object.***  

 **Role**: To access the data of the hybrid shape wrap curve surface object.
 This data includes:
 
 - Two support surfaces, one at each limit of the wrap curve surface
 - Two curves, one for each support surface
 - The curve closing points
 
 Use the CATIAHybridShapeFactory to create a HybridShapeWrapCurve object.
 
   **See also:** 

---

 ## Property Index
 
    [**FirstCurvesConstraint**](#FirstCurvesConstraint)
  Returns or sets constraint at first curves of the WrapCurve.
 
    [**LastCurvesConstraint**](#LastCurvesConstraint)
  Returns or sets constraint at last curves of the WrapCurve.
 
    [**Surface**](#Surface)
  Returns or sets the surface to deform of the WrapCurve.

 ## Method Index
 
    [**GetCurves**](#GetCurves)
  Returns a curve from the WrapCurve.
 
    [**GetNumberOfCurves**](#GetNumberOfCurves)
  Returns the number of couples of curves of the WrapCurve.
 
    [**GetReferenceDirection**](#GetReferenceDirection)
  Gets the reference direction projection of the wrap curve feature.
 
    [**GetReferenceSpine**](#GetReferenceSpine)
  Returns the reference spine of the wrap curve feature.
 
    [**InsertCurves**](#InsertCurves)
  Inserts a couple of reference curve and target curve to the wrap curve.
 
    [**InsertReferenceCurve**](#InsertReferenceCurve)
  Inserts a of reference curve to the wrap curve.
 
    [**RemoveCurves**](#RemoveCurves)
  Removes a couple of reference curve and target curve from the WrapCurve.
 
    [**SetReferenceDirection**](#SetReferenceDirection)
  Sets the reference direction projection to the wrap curve feature.
 
    [**SetReferenceSpine**](#SetReferenceSpine)
  Sets the reference spine to the wrap curve feature.

 ## Properties   

 **Example**:
 
 This example retrieves in `FirstCurvesConstraint` the constraint at first curves
 of the `ShpWrapCurve` hybrid shape WrapCurve feature.


 **Example**:
 
 This example retrieves in `LastCurvesConstraint` the constraint at last curves
 of the `ShpWrapCurve` hybrid shape WrapCurve feature.


 **Example**:
 
 This example retrieves in `SurfaceToDeform` the surface to deform
 of the `ShpWrapCurve` hybrid shape WrapCurve feature.


 ## Methods   

   **Parameters:**

     iPosition
        The position of the curves in the list of curves. 
 
     oReferenceCurve
       the reference curve. 
 
     oTargetCurve
       the target curve.
   **Legal values**: can be egal to Nothing. In this case, the associated ref curve will be fixed.
 
 **Example**:
 
 This example retrieves in `WrapCurveRefCurve` the first reference curve 
 of the `ShpWrapCurve` hybrid shape WrapCurve feature and retrieves in `WrapCurveTargCurve`
 the first target curve of the `ShpWrapCurve` hybrid shape WrapCurve feature.


   **Returns:** 
         The number of couples of curves
     **Legal values**: positive or null.
 
 **Example**:
 
 This example retrieves in `NumberOfCurves` the number of couples of curves
 of the `ShpWrapCurve` hybrid shape WrapCurve feature.


   **Parameters:**

     oDirectionType
        type of direction.
     **Legal values**: 1 = reference direction is computed,
       and 2 = user direction.
   
     oDirection
        curve to be added as a direction, if oDirectionType = 2.
 **Example**:
 
 This example retrieves in `RefDirection` the reference direction
 of the `ShpWrapCurve` hybrid shape WrapCurve feature and 
 in `RefDirectionType` the reference direction
 of the `ShpWrapCurve` hybrid shape WrapCurve


   **Parameters:**

     oSpineType
        type of spine.
     **Legal values**: 1 = Reference Spine is equal to the first reference curve, 
       and 2 = user spine.
   
     oSpine
        curve to be added as a spine, if iSpineType = 2.
 
 **Example**:
 
 This example retrieves in `RefSpine` the reference spine
 of the `ShpWrapCurve` hybrid shape WrapCurve feature and
 in `RefSpineType` the reference spine type.


   **Parameters:**

     iPosition
        The position of the curves in the list of curves. 
     **Legal values**: 0 for the end of the list, or positive and not null.
 
     iReferenceCurve
       the reference curve. 
   
Sub-element(s) supported (see 

 object):  
 and 
.  
     iTargetCurve
       the target curve.
   
Sub-element(s) supported (see 
 object):  
 and 
.  
 **Example**:
 
 This example sets the `RefCurveForWrapCurve` curve and the `TargCurveForWrapCurve` curve
 at the end of the list to the `ShpWrapCurve` hybrid shape WrapCurve feature.


   **Parameters:**

     iPosition
        The position of the curves in the list of curves. 
     **Legal values**: 0 for the end of the list, or positive and not null.
 
     iReferenceCurve
       the reference curve. 
   
Sub-element(s) supported (see 

 object):  
 and 
.  **Example**:
 
 This example sets the `RefCurveForWrapCurve` curve 
 at the end of the list to the `ShpWrapCurve` hybrid shape WrapCurve feature.


   **Parameters:**

     iPosition
        The position of the curves in the list of curves. 
     **Legal values**: positive, not null and lower to numberOfCurves
 
 **Example**:
 
 This example removes the first couple of reference curve and target curve 
 of the `ShpWrapCurve` hybrid shape WrapCurve feature.


   **Parameters:**

     iDirection
        curve to be added as a direction, if iDirectionType = 2.
 **Example**:
 
 This example sets the `RefDirection` curve as the reference direction
 of the `ShpWrapCurve` hybrid shape WrapCurve feature.


   **Parameters:**

     iSpine
        curve to be added as a spine.
   
Sub-element(s) supported (see 

 object):  
, 
. 
 **Example**:
 
 This example sets the `Curve10` curve as the reference Spine
 of the `ShpWrapCurve` hybrid shape WrapCurve feature.


---
