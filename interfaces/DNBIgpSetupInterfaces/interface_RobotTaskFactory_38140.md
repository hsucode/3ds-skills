# RobotTaskFactory (Object)

*** Represents the Task Creation Factory for Robots.***  

 **Role**: Robot Task Factory is the object used to create robot tasks.

The following code snippet can be used to obtain the Robot Task Factory from the robot product. 

""---

 ## Method Index
 
    [**CreateRobotTask**](#CreateRobotTask)
  Creates a Robot Task

    [**DeleteRobotTask**](#DeleteRobotTask)
  Removes the required Robot Task.
 
    [**GetAllRobotTasks**](#GetAllRobotTasks)
  Retrieves the list of Robot Tasks owned by a Robot.

 ## Methods   

   **Parameters:**

     iName
      The Robot Task Name.
 
     oRobotTask
      The Created Robot Task.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Robot Task was successfully created.
     E_FAIL 
     The Robot Task creation failed.

   **Example:**
   The following example creates a robot task for a robot.


   **Parameters:**

     iRobotTask
      The Robot Task to be Removed.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Robot Task could be successfully deleted.
     E_FAIL 
     The deletion of Robot Task failed.

   **Example:**
   The following example deleted a robot task of a robot.


   **Parameters:**

     oRobotTaskList
      The Robot Task List.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Robot Task List could be successfully queried.
     E_FAIL 
     The Robot Task List could not be retrieved.

   **Example:**
   The following example Retrieves the list of Robot Tasks for the Robot.


---
