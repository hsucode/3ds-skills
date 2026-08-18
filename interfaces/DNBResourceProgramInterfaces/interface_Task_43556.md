# Task (Object)

*** Represents the Task of a resource.***  

 **Role**: Task is the object used to access and manage the attributes of the task.

The following code snippet can be used to obtain the Task from the Resource program manager. 

""---

 ## Method Index
 
    [**GetName**](#GetName)
  Get the name of the Task

    [**GetResource**](#GetResource)
  Gets the Owning Resource

    [**SetName**](#SetName)
  Set the name of the task

 ## Methods   

   **Parameters:**

     oName
      The user defined name of the Task.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The name of the task was corrrectly retrieved
     E_FAIL 
     The name of the task was not corrrectly retrieved

   **Example:**
   The following example get the name of the task.


   **Parameters:**

     oRes
      The Owning Resource.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The owning resource was corrrectly retrieved
     E_FAIL 
     The owning resource was not corrrectly retrieved

   **Example:**
   The following example retrieves the owning resource of the task.


   **Parameters:**

     iName
      The user defined name of the Task.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The name of the task was set corrrectly 
     E_FAIL 
     The name of the task was not set corrrectly 

   **Example:**
   The following example set the name of the task.


---
