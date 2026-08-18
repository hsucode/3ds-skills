# RobotTask (Object)

*** Represents the Robot Task.***  

 **Role**: The interface is used manage activities under a Robot Task.

The following code snippet can be used to obtain the Robot Task from a Robot Task Factory.

   
The Robot Task can also be obtained from an activity of the type RobotTask.

""---

 ## Method Index
 
    [**CreateAfterOperation**](#CreateAfterOperation)
  Creates Operation as a child of Robot Task.
 
    [**CreateCallTask**](#CreateCallTask)
  Creates a calltask inside a Robot Task

    [**CreateOperation**](#CreateOperation)
  Creates Operation as a child of Robot Task.
 
    [**DeleteOperations**](#DeleteOperations)
  Deletes the required list of Operations.
 
    [**GetAllOperations**](#GetAllOperations)
  Retrieves the List of Operations of Robot Task.

 ## Methods   

   **Parameters:**

     iAfterOperation
      The Operation after which the required operation is to be created.
 
     oCreatedOperation
      The Created Operation.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The operation was successfully created.
     E_FAIL 
     The operation could not be created.

   **Example:**
   The following example creates an Operation


   **Parameters:**

     iRobotTask
      The task to be called in the current robot task
 
     iAfterOperation
      The Operation after which the required operation
   is to be created..
 
     iWhere
      The postion of where the task needs to be inserted Before(0) After(1)
 
     oCreatedCallTask
      The created call task

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The call task was successfully created.
     E_FAIL 
     The call task could not be created.

   **Example:**
   The following example creates An Operation


   **Parameters:**

     iReferenceOperation
      The Reference Operation after which the Operation has to be created and
   whose properties will be copied to the created operation.
 
     iAfterOperation
      The Operation after which the required operation is to be created.
   (Pass NOTHING if Reference Operation is specified)
 
     oCreatedOperation
      The Created Operation.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The operation was successfully created.
     E_FAIL 
     The operation could not be created.

   **Example:**
   The following example creates an Operation


   **Parameters:**

     iOperationList
      The list of Operations to be deleted.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The operation list was successfully deleted.
     E_FAIL 
     The operation list could not be created.

   **Example:**
   The following example creates an Operation


   **Parameters:**

     oOperationList
      The list of Operations 

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The operation list was successfully queried.
     E_FAIL 
     The operation list could not be queried.

   **Example:**
   The following example creates An Operation


---
