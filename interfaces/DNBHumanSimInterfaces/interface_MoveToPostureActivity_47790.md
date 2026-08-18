# MoveToPostureActivity (Object)

*** The object that represents an MoveToPosture(MTP) Activity.***  

 MTP allows to store a target posture
 for a specific manikin at a specific time in the process. When a MTP is created, the current posture of
 the manikin along with any constraints (if any).---

 ## Property Index
 
    [**AccelerationPercent**](#AccelerationPercent)
  Returns or Sets Acceleration Percentage
 
    [**CornerRounding**](#CornerRounding)
  Returns or Sets Corner Rounding
 
    [**MotionBasis**](#MotionBasis)
  Returns or Sets Motion-Basis
 (see 
 
    [**Referential**](#Referential)
  Returns or Sets Manikin Referential
 (see 
 
    [**SpeedPercent**](#SpeedPercent)
  Returns or Sets Speed Percentage

 ## Method Index
 
    [**AddConstraint**](#AddConstraint)
  Adds the given constraint to MoveToPosture activity

    [**ApplyPostureToManikin**](#ApplyPostureToManikin)
  Set the MoveToPosture(MTP) Activity's DegreeOfFreedom(DOF) values onto Manikin (which owns this MTP activity).
 
    [**GetConstraint**](#GetConstraint)
  Returns the constraint at given index

    [**GetJointValues**](#GetJointValues)
  Gets the Manikin's Position and Posture values in 137 doubles.
 
    [**GetNumberOfConstraints**](#GetNumberOfConstraints)
  Returns the number of constraints on the MoveToPosture activity

    [**GetPartRelation**](#GetPartRelation)
  DEPRECATED.
 
    [**GetPosition**](#GetPosition)
  This gets the position value in 12 doubles

    [**GetPostureValues**](#GetPostureValues)
  Gets the Manikin's Posture values in 131 doubles.
 
    [**GetSegmentValues**](#GetSegmentValues)
  Gets the DOF values of the given segment from MoveToPosture activity

    [**HasPartRelation**](#HasPartRelation)
  DEPRECATED.
 
    [**RemoveConstraint**](#RemoveConstraint)
  Removes the given constraint from MoveToPosture activity

    [**SetCurrentConstraintSet**](#SetCurrentConstraintSet)
  Set the current Constraints existing on Manikin onto MoveToPosture activity
 
    [**SetJointValues**](#SetJointValues)
  Sets the Manikin's Position and Posture values with 137 doubles.
 
    [**SetPartRelation**](#SetPartRelation)
  DEPRECATED.
 
    [**SetPartRelationWithOffset**](#SetPartRelationWithOffset)
  DEPRECATED.
 
    [**SetPosition**](#SetPosition)
  Sets the Manikin's position value in the MoveToPosture Activity.
 
    [**SetPostureValues**](#SetPostureValues)
  Sets the Manikin's Posture values with 131 values

    [**SetSegmentValues**](#SetSegmentValues)
  Sets the given DOF values for Segments from MoveToPosture activity

 ## Properties   

 ## Methods   

   **Parameters:**

     piConstraint
    Constraint to be added.
 (see 

 for list of possible values)

   **Parameters:**

     iIndex
    Index in the constraint-list to be retrieved

   **Returns:** 
    pioConstraint Constraint at given index
 (see 
 for list of possible values)

   **Parameters:**

     oJointVals
    Joint Values

   **Returns:** 
    iNumber Number of Constraints

   **Parameters:**

     oTransMatrix
    The first nine represent succcessively the components of the x-axis,
 y-axis, and z-axis.
 The last three represent the coordinates of the origin point.

   **Parameters:**

     oPosVals
    Posture values

   **Parameters:**

     inSegName
    Name of the Segment
 
     oDofVals
    Dof values of constraint, array of size 3

   **Parameters:**

     piConstraint
    Constraint to be removed.
 (see 

 for list of possible values)

   **Parameters:**

     oJointVals
    Joint Values

   **Parameters:**

     oTransMatrix
    The array initialized with the components to set to the
 Manikin's position.
 The first nine represent succcessively the components of the x-axis,
 y-axis, and z-axis.
 The last three represent the coordinates of the origin point.

   Example:  


   **Parameters:**

     oPosVals
    Posture values

   **Parameters:**

     inSegName
    Name of the Segment
 
     oDofVals
    Dof values of constraint, array of size 3

---
