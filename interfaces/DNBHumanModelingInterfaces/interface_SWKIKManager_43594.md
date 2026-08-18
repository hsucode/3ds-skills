# SWKIKManager (Object)

*** This interface represents the IK manager of the manikin.***  

 The methods on this interface allow to move the manikin in
 inverse kinematics.
---

 ## Property Index
 
    [**Behavior**](#Behavior)
  Returns or sets the IK behaviors for this manikin.
 
    [**Manikin**](#Manikin)
  Returns the manikin which owns this IK manager.
 
    [**NumberOfConstraints**](#NumberOfConstraints)
  Returns the total number of constraints on the manikin.

 ## Method Index
 
    [**AddConstraint**](#AddConstraint)
  Add a constraint with the given end effector.
 
    [**AddConstraintFrom**](#AddConstraintFrom)
  Add a new constraint identical to the one given.
 
    [**GetConstraint**](#GetConstraint)
  Returns the constraint at index piIndex.
 
    [**RemoveAllConstraints**](#RemoveAllConstraints)
  Remove all existing constraints on the manikin.
 
    [**RemoveConstraint**](#RemoveConstraint)
  Remove the given constraint.
 
    [**Resolve**](#Resolve)
  Launch the IK solver to minimize the potential functions of   

 the constraints (i&#x2e;e&#x2e; reach all defined targets).

 ## Properties   

 ## Methods   

   **Parameters:**

     piEndEffector
    The short name of the last segment (the end of the chain, i.e. the end effector).

     poConstraint
    The constraint created.

   **Parameters:**

     piConstraintFrom
    The constraint to copy. 
     poCreatedConstraint
    The new constraint

   **Parameters:**

     piConstraintToRemove
    The constraint to remove.
