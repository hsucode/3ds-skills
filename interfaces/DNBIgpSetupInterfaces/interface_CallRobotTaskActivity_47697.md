# CallRobotTaskActivity (Object)

*** Interface representing a CallRobotTaskActivity.***  

 **Role**: This interface is used to analyze the CallRobotTask activity

The following code snippet can be used to obtain a CallRobotTaskActivity from a selected Activity 

""---

 ## Method Index
 
    [**GetPointedTaskName**](#GetPointedTaskName)
  Gets the name of the Pointed RobotTask.
 
    [**GetTask**](#GetTask)
  Gets the Pointed RobotTask.
 
    [**SetTask**](#SetTask)
  Sets the Pointed RobotTask.

 ## Methods   

   **Parameters:**

     oRobotTaskName
      The name of the RobotTask being pointed.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The pointed RobotTask name is retrieve successfully.
     E_FAIL 
     Unable to retrieve the pointed RobotTask name.

   **Example:**
   The following example shows how to retrieve the pointed RobotTask


   **Parameters:**

     oRobotTask
      The RobotTask pointed by this Activity.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The RobotTask is retrieve successfully.
     E_FAIL 
     Unable to retrieve the RobotTask.

   **Example:**
   The following example shows how to retrieve the pointed RobotTask


   **Parameters:**

     iTargetRobotTask
      The Desired Pointed Task.
 
     oListOfPointingTasks
      The List of RobotTasks which have the cyclic dependancy.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The RobotTask is set successfully.
     E_FAIL 
     Unable to set the RobotTask (either the RobotTask belongs to a different robot or existing cyclic dependancy).

   **Example:**
   The following example shows how to set the desired RobotTask


---
