# MoveActionActivity (Object)

*** Interface representing a Move Activity inside a generic Action (Close Gun/Open Gun etc).***  

 **Role**: This interface is used to retieve/assign the value of motion targets/attributes 
 for the Move Activity.

The following code snippet can be used to obtain a MoveActionActivity from a selected Activity 

""---

 ## Property Index
 
    [**HomeName**](#HomeName)
   Sets and Retreives Home Name corresponding to the activity target

    [**JointValues**](#JointValues)
  This property returns and sets the joint values for the Move activity.
 
    [**TargetType**](#TargetType)
  Retreives Target Type depending on the defined target("HOME" / "JOINT")

 ## Properties   

   **Returns:** 
    oHomeName     Home Name stored as the target.
 
   **Parameters:**

     iHomeName
        The specified Home Name as the activity target

   Example:  


   **Returns:** 
    oJointVal     The joint values for the Move activity.
 
   **Parameters:**

     iJointVal
        The specified joint values for the move activity.

   Example:  


   **Returns:** 
    oTargetType     The Target Type for the Move.
 
   Example:  


---
