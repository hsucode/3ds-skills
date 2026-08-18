# RobotTaskCloneFactory (Object)

*** Represents the Clone Factory for Robot Tasks.***  

 **Role**: Robot Clone Task Factory is the object used to clone robot tasks.

The following code snippet can be used to obtain the Robot Task Factory from the robot product. 

""---

 ## Method Index
 
    [**CloneTaskInAnotherRobot**](#CloneTaskInAnotherRobot)
  Clones a given Robot Task with in another robot.
 
    [**CloneTaskInSameRobot**](#CloneTaskInSameRobot)
  Clones a given Robot Task with in the same robot.

 ## Methods   

   **Parameters:**

     iSrcRobotTask
      The Robot task that needs to be cloned.
 
     iTargetTaskName
      The name for the cloned robot task.
 
     iTargetTaskName
      The transformation that needs to be applied on the targets (w.r.t the robot).
 
     oClonedRobotTask
      The resultant cloned robot task.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Robot Task cloning was successful.
     E_FAIL 
     The Robot Task cloning was unsuccessful.

   **Example:**
   The following example show how to clone a task.


   **Parameters:**

     iSrcRobotTask
      The Robot task that needs to be cloned.
 
     iTargetTaskName
      The name for the cloned robot task.
 
     oClonedRobotTask
      The resultant cloned robot task.
 
     iTargetTaskName
      The transformation that needs to be applied on the targets (w.r.t the robot).

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Robot Task cloning was successful.
     E_FAIL 
     The Robot Task cloning was unsuccessful.

   **Example:**
   The following example show how to clone a task.


---
