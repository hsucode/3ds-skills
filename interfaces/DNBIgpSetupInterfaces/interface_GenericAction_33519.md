# GenericAction (Object)

*** Interface representing a GenericAction.***  

 **Role**: This interface is used to work with GenericAction which consists of a
 predefined list of Atomic activities.

The following code snippet can be used to obtain a GenericAction from a selected Activity 

""---

 ## Method Index
 
    [**GetAtomicActivities**](#GetAtomicActivities)
  Retreives the list of Atomic activities for the action.

 ## Methods   

   **Parameters:**

     oAtomicActivities
      The List of Atomic activities.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
     S_OK
     List of Atomic activities is successfully returned
     E_FAIL 
     List of Atomic activities could not be obtained

   Example:  


---
