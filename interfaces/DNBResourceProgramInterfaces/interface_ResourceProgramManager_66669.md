# ResourceProgramManager (Object)

*** Represents the Resource Program manager of a resource.***  

 **Role**: Resource Program manager is the object used to access the tasks associated to the resource.

The following code snippet can be used to obtain the Resource Program manager from the robot product. 

""---

 ## Method Index
 
    [**GetAllTasks**](#GetAllTasks)
  Retrieves all the Tasks corresponding to this Resource.
 
    [**GetTask**](#GetTask)
  Retrieves the Tasks corresponding to the given Task Name.

 ## Methods   

   **Parameters:**

     oTaskList
      The list of Tasks.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Tasks were corrrectly retrieved
     E_FAIL 
     The Tasks were not corrrectly retrieved

   **Example:**
   The following example retrieves the list of tasks on the resource.


   **Parameters:**

     iTaskName
      The name of the Task.
 
     oTask
      The output Task.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Task was corrrectly retrieved
     E_FAIL 
     The Task was not corrrectly retrieved

   **Example:**
   The following example Retrieves the task corresponding the given task name.


---
