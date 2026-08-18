# Operation (Object)

*** Represents an Operation.***  

 **Role**: The interface is used manage the activities under an Operation and its attributes.

The following code snippet can be used to obtain an Operation from a Robot Task.

   
The Operation can also be obtained from an activity of the type Operation.

""---

 ## Method Index
 
    [**CreateRobotMotion**](#CreateRobotMotion)
  Creates Robot Motion as a child of Operation.
 
    [**GetActions**](#GetActions)
  Retrieves all the Basic Actions under the operation.
 
    [**GetRobotMotion**](#GetRobotMotion)
  Retrieves the RobotMotion.
 
    [**GetViaMode**](#GetViaMode)
  Retrieves the via mode of the operation.
 
    [**SetViaMode**](#SetViaMode)
  Sets the Via Mode of the Operation.

 ## Methods   

   **Parameters:**

     iRefAct
      Reference activity After/Before which the Target 
   Motion needs to be created.
 
     iBefore
      Created Target Motion can be Predecessor(True)/Successor(False)
   to Reference activity.
 
     oTargetMotion
      The created Robot Motion.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Robot Motion could be successfully created
     E_FAIL 
     The Robot Motion could not be created.

   **Example:**
   The following example creates a robot motion as a child of Operation.


   **Parameters:**

     oChildrenList
      Returns the Basic Actions of the Robot

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The actions could be successfully queried
     E_FAIL 
     The actions could not be queried.

   **Example:**
   The following example gets the actions of the current Operation.


   **Parameters:**

     oRobotTargetMotion
      Returned  RobotMotion

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The Robot Motion could be successfully queried
     E_FAIL 
     The Robot Motion could not be queried.

   **Example:**
   The following example gets the robot motion of the current Operation.


   **Parameters:**

     index
      The Via Mode (1 if the target is a  via point and  0 if the Target is Untyped (process)).  

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The via mode was successfully queried.
     E_FAIL 
     The via mode could not be queried.

   **Example:**
   The following example retrieves the Via Mode of the Operation.


   **Parameters:**

     index
      The Via Mode (1 if the target is a  via point and  0 if the Target is Untyped (process)).  

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     The via mode was successfully set.
     E_FAIL 
     The via mode could not be set.

   **Example:**
   The following example sets the Via Mode of the Operation.


---
