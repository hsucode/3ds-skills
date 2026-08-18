# ActiveTask (Object)

*** Represents the Active task of the resource in conjunction with a particular activity.***  

 **Role**: Active Task is the object used to access and manage the active task 
 set for all the resources assigned for the activity. 

The following code snippet can be used to obtain the Active Task from the activity. 

""---

 ## Method Index
 
    [**GetActiveTask**](#GetActiveTask)
  Retrieves the Active Task for an activity for a particular Resource.
 
    [**SetActiveTask**](#SetActiveTask)
  Defines the Active Task for an activity for a particular Resource.

 ## Methods   

   **Parameters:**

     iResource
      The resources.
 
     oTask
      The Active Task.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The status could be successfully queried from the activity
     E_FAIL 
     The query failed.

   **Example:**
   The following example get the active task of the particular resource in the activity.


   **Parameters:**

     iResource
      The resources that owns the Task.
 
     iTask
      The Tasks to be made active.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Active Task was corrrectly set
     E_FAIL 
     The Active Task was not corrrectly set

   **Example:**
   The following example sets Active Task for an activity for a particular Resource.


---
