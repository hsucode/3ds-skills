# HybridShapeFill (Object)

 The Fill feature : an Fill is made up of a face to process
 and one Fill parameter.  

---

 ## Property Index
 
    [**AdvancedTolerantMode**](#AdvancedTolerantMode)
  Returns or sets the tolerant mode taken into account during fill construction.
 
    [**Constraint**](#Constraint)
  Returns or sets the passing point for the Fill.
 
    [**Continuity**](#Continuity)
  Returns or sets the continuity between the support and fill.
 
    [**Detection**](#Detection)
  Returns or sets the Canonical portion detection option.
 
    [**MaximumDeviationValue**](#MaximumDeviationValue)
  Sets or Gets the maximum deviation allowed for smoothing operation in fill commnd.
 
    [**PlaneOnlyMode**](#PlaneOnlyMode)
  Returns or sets whether Planar Boundaries only should be considered during fill operation.
 
    [**TolerantMode**](#TolerantMode)

 ## Method Index
 
    [**AddBound**](#AddBound)
  Adds an boundary to the hybrid shape fill feature object.
 
    [**AddSupportAtBound**](#AddSupportAtBound)
  Inserts the support at specified boundary in the Fill.
 
    [**AppendConstraint**](#AppendConstraint)
  Appends an constraint to the hybrid shape fill feature object.
 
    [**GetBoundAtPosition**](#GetBoundAtPosition)
  Retrieves the boundary at specified position in the hybrid shape fill feature object.
 
    [**GetBoundPosition**](#GetBoundPosition)
  Retrieves the position of a boundary used by the hybrid shape fill feature object.
 
    [**GetBoundSize**](#GetBoundSize)
  Returns the number of boundaries in the Fill object.
 
    [**GetBoundaryContinuity**](#GetBoundaryContinuity)
  Returns the continuity mode for a boundary at specified position in the Fill.
 
    [**GetConstraintAtPosition**](#GetConstraintAtPosition)
  Retrieves the constraint at specified position in the hybrid shape fill feature object.
 
    [**GetConstraintsSize**](#GetConstraintsSize)
  Returns the number of constraints in the Fill object.
 
    [**GetSupportAtPosition**](#GetSupportAtPosition)
  Retrieves the support at specified position in the hybrid shape fill feature object.
 
    [**InsertBoundAfterPosition**](#InsertBoundAfterPosition)
  Inserts the boundary after specified position in the Fill.
 
    [**RemoveAllBound**](#RemoveAllBound)
  Removes all boundaries of the hybrid shape fill feature object.
 
    [**RemoveAllConstraints**](#RemoveAllConstraints)
  Removes all constraints.
 
    [**RemoveBoundAtPosition**](#RemoveBoundAtPosition)
  Removes boundary at specified position in hybrid shape fill feature object.
 
    [**RemoveConstraint**](#RemoveConstraint)
  Removes constraint at specified position in hybrid shape fill feature object.
 
    [**RemoveSupportAtPosition**](#RemoveSupportAtPosition)
  Removes support at specified position in hybrid shape fill feature object.
 
    [**ReplaceBoundAtPosition**](#ReplaceBoundAtPosition)
  Replaces the boundary at specified position in the Fill.
 
    [**ReplaceConstraint**](#ReplaceConstraint)
  Replaces the constraint at specified position in the Fill.
 
    [**ReplaceSupportAtPosition**](#ReplaceSupportAtPosition)
  Replaces the support at specified position in the Fill.
 
    [**SetBoundaryContinuity**](#SetBoundaryContinuity)
  Sets the continuity mode for a boundary at specified position in the Fill.

 ## Properties   

 **Example**:
 
 This example retrieves in `oMode` the tolerant mode
 for the `Fill` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Element` the passing point
 for the `Fill` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oContinuity` the continuity type
 for the `Fill` hybrid shape feature.


 **Example**:
 This example retrieves in `DeviationValue` the maximum deviation value for the
 `Fill` hybrid shape feature.


   **Deprecated:** 
    V5R26 
 Use 
 Returns or sets the Tolerant mode option.
 **Role**: To activate or not the tolerant mode option 
      TRUE  : Tolerant mode is active. Uses deviation parameter to do tolerant fill.
      FALSE : Tolerant mode is not active.
 
 **Example**:
 This example retrieves in `tolMode` the tolerant mode for the
 `Fill` hybrid shape feature.


 ## Methods   

   **Parameters:**

     iBoundary
   		The boundary(curve) to be added to the hybrid shape fill feature object.
 
 **Example**:
 
 The following example adds the `iBoundary` curve to the 
 `Fill` object.


   **Parameters:**

     iBoundary
         Reference of the boundary object to which support has to be added.
 
     iSupport
   		Reference of the support object to be added.
 
 **Example**:
 
 This example adds supports in the Fill feature `Fill`
 to specified `iBoundary` boundary


   **Parameters:**

     iConstraint
   		The constraint to be appended.
 
 **Example**:
 
 The following example appends the `iConstraint` constraint to the 
 `Fill` object.


   **Parameters:**

     iPos
   		The position of the boundary to retrieve.
 
 **Example**:
 
 The following example gets the `oBoundary` boundary of the 
 `Fill` object at the position `iPos`.


   **Parameters:**

     iBoundary
   		The boundary whose position has to be retrieved.
 
 **Example**:
 
 The following example gets the `oPos` position of the `iBoundary` 
 boundary in the `Fill` object.


   **Parameters:**

     oSize
        Number of boundaries in the Fill.
 
 **Example**:
 
 This example retrieves the number of boundaries
 in the `Fill` hybrid shape fill.


   **Parameters:**

     iPos
        Position at which the continuity should be retrieved.
 
     oContinuity
         Continuity retrieved between the support and the fill.
 **Legal values**:
 
 0
 Continuity in point (C0)
 1
 Continuity in tangency (C1)
 2
 Continuity in curvature (C2)

 **Example**:
 
 This example retrieves in `oContinuity` the continuity
 at the specified position of `Fill` hybrid shape fill feature.


   **Parameters:**

     iPos
   		The position of the constraint to retrieve.
 
 **Example**:
 
 The following example gets the `oConstraint` constraint of the 
 `Fill` object at the position `iPos`.


   **Parameters:**

     oSize
        Number of constraints in the Fill.
 
 **Example**:
 
 This example retrieves the number of constraints
 in the `Fill` hybrid shape fill.


   **Parameters:**

     iPos
   		The position of the support to retrieve.
 
 **Example**:
 
 The following example gets the `oSupport` support of the 
 `Fill` object at the position `iPos`.


   **Parameters:**

     iBoundary
         Reference of the boundary object to be inserted.
 
     iPos
        Position after which the element should be inserted.
 
 **Example**:
 
 This example inserts the boundary in the Fill feature `Fill`
 after position `iPos`


 **Example**:
 
 The following example removes all boundaries of the `Fill` object.


   **Parameters:**

     iPos
   		The position of the boundary to remove.
 
 **Example**:
 
 The following example removes the boundary object from the 
 `Fill` object at the position `iPos`.


   **Parameters:**

     iPos
   		The position of the constraint to remove.
 
 **Example**:
 
 The following example removes the constraint object from the 
 `Fill` object at the position `iPos`.


   **Parameters:**

     iPos
   		The position of the support to remove.
 
 **Example**:
 
 The following example removes the support object from the 
 `Fill` object at the position `iPos`.


   **Parameters:**

     iBoundary
         Reference of the boundary object to be replaced.
 
     iPos
        Position at which the boundary should be replaced.
 
 **Example**:
 
 This example replaces the boundary in the Fill feature `Fill`
 at specified position `iPos`


   **Parameters:**

     iPos
        Position at which the constraint should be replaced.
 
     iConstraint
         Reference of the constraint object to be replaced.
 
 **Example**:
 
 This example replaces the constraint in the Fill feature `Fill`
 at specified position `iPos`


   **Parameters:**

     iSupport
         Reference of the support object to be replaced.
 
     iPos
        Position at which the support should be replaced.
 
 **Example**:
 
 This example replaces the support in the Fill feature `Fill`
 at specified position `iPos`


   **Parameters:**

     iContinuity
         Continuity between the support and the fill.
 **Legal values**:
 
 0
 Continuity in point (C0)
 1
 Continuity in tangency (C1)
 2
 Continuity in curvature (C2)

     iPos
        Position at which the continuity should be set.
 
 **Example**:
 
 This example sets the continuity in the Fill feature `Fill`
 at specified position `iPos`


---
