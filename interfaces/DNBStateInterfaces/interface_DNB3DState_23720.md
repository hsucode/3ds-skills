# DNB3DState (Object)

*** Interface representing the 3D State object.***  

 **Role**: Represents a 3D State object and provides APIs to
 update an existing 3D state object.

---

 ## Property Index
 
    [**StateName**](#StateName)
  Returns or sets the Name of the 3D State.

 ## Method Index
 
    [**Add3DPosition**](#Add3DPosition)
  Adds the specified 3D Position to the given  
 3D state as a child.
 
    [**Add3DState**](#Add3DState)
  Adds the specified 3D state to the given 
 3D state as a child.
 
    [**Assign3DState**](#Assign3DState)
  Assigns the 3D state to a specified process, based on the given condition.
 
    [**GetChildren**](#GetChildren)
  Returns the list of all the 3D states  or 3D positions 
 or both, managed by the given 3D state.
 
    [**GetConditionName**](#GetConditionName)
  Returns the condition type on which the 3D State has been assigned 
 to a specified activity.
 
    [**GetNumberOfChildren**](#GetNumberOfChildren)
  Returns the number of 3D states  or 3D positions 
 or both, managed by the given 3D state.
 
    [**GetNumberofRelatedActivities**](#GetNumberofRelatedActivities)
  Returns the number of activities/processes associated with the 3D State based on 
 the condition on which the state has been assigned.
 
    [**GetParent**](#GetParent)
  Returns the parent for the 3D State 

    [**GetRelatedActivities**](#GetRelatedActivities)
  Returns the list of activities/processes associated with the 3D State based on 
 the condition on which the state has been assigned.
 
    [**GetRelatedObject**](#GetRelatedObject)
  Returns the product/resource/MA/ASTMA on which the given state is being defined.
 
    [**Remove3DPosition**](#Remove3DPosition)
  Removes the specified 3D position from the given 
 3D state�s definition list 

    [**Remove3DState**](#Remove3DState)
  Removes the specified 3D state from the given 
 3D state�s definition list 

    [**Unassign3DState**](#Unassign3DState)
  Unassigns the 3D state from a specified process.

 ## Properties   

 **Example:**
 
 This example fetches the Name of a 3D State.


 This example sets the Name of a 3D State.


 ## Methods   

   **Parameters:**

     iPosition
       The 3D position object to be added.

 **Example:**
 
 This example adds a specified 3D position to a 3D State as a child.


   **Parameters:**

     iState
       The 3D State object to be added.

 **Example:**
 
 This example adds a specified 3D state to a 3D State as a child.


   **Parameters:**

     iProcess
       The activity to which the 3D state is to be assigned.
 
     iCondition
       The condition on which the 3D state is assigned to the specified process.
    iCondition should be one of "Begin Condition" or "End Condition" or "3D Context"
 
 **Example:**
 
 This example assigns myState to mySelectedAct as a "Begin Condition" .


   **Parameters:**

     iType
       The type of children to be obtained which can be "3D State" or "3D Position" or "All".

   **Returns:** 
    oChildrenArray    The list of 3D states  or 3D positions or both, managed by the given 3D state.

 **Example:**
 
 This example returns the list of 3D States managed by myState.


   **Parameters:**

     iRelatedActivity
       The activity to which the 3D state has been assigned based on a condition.

   **Returns:** 
    oConditonName    The condition type on which the 3D State has been assigned and can have the 
    value as "Begin Condition" or "End Condition" or "3D Context"

 **Example:**
 
 This example returns the condition on which the given activity has been assigned to the state.


   **Parameters:**

     iType
       The type of children to be obtained which can be "3D State" or "3D Position" or "All".

   **Returns:** 
    oNumberOfChild    The number of 3D states  or 3D positions or both, managed by the given 3D state.

 **Example:**
 
 This example returns the number of 3D States managed by myState.


   **Parameters:**

     iConditionType
       The condition on which the state has been assigned.
    The condition type should be one of "Begin Condition" or "End Condition" or "3D Context" or "All".

   **Returns:** 
    oNumActivities    The number of activities assigned to the given 3D state based on the specified condition.

 **Example:**
 
 This example returns the number of activities assigned to myState as a "End Condition".


   **Returns:** 
    oParent    The parent under which the 3D state has been created which could be "3D States" or 
    "Mfg Positions"

 **Example:**
 
 This example returns the number of activities assigned to myState as a "End Condition".


   **Parameters:**

     iConditionType
       The condition on which the state has been assigned.
    The condition type should be one of "Begin Condition" or "End Condition" or "3D Context" or "All".

   **Returns:** 
    oActivitiesArray    The list of activities assigned to the given 3D state based on the specified condition.

 **Example:**
 
 This example returns the list of activities assigned to myState as a "End Condition".


   **Returns:** 
    oRelatedObj    The product/resource/MA/ASTMA on which the given state is being defined.

 **Example:**
 
 This example returns the product/resource/MA/ASTMA on which the given state is being defined.


   **Parameters:**

     iPosition
       The 3D position object to be removed.

 **Example:**
 
 This example removes a specified 3D state from a 3D state's definition list .


   **Parameters:**

     iState
       The 3D State object to be removed.

 **Example:**
 
 This example removes a specified 3D state from a 3D state's definition list .


   **Parameters:**

     iProcess
       The activity from which the 3D state is to be unassigned.

 **Example:**
 
 This example unassigns myState from mySelectedAct.


---
