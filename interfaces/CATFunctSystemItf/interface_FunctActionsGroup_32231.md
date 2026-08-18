# FunctActionsGroup (Object)

***   The interface to access a group of functional actions in a system.***  

---

 ## Property Index
 
    [**ActionsCount**](#ActionsCount)
  Get the count of actions referenced by the actions' group.

 ## Method Index
 
    [**Add**](#Add)
  Adds an action to the actions' group.
 
    [**GetExtremities**](#GetExtremities)
  Get coordinates of Input and Output extremities.
 
    [**Remove**](#Remove)
  Removes an action from the actions' group.
 
    [**RemovePosition**](#RemovePosition)
  Removes an action from the actions' group.
 
    [**Retrieve**](#Retrieve)
  Returns an action using its index or its name from the actions
 group.
 
    [**SetExtremities**](#SetExtremities)
  Set coordinates of Input and Output extremities.

 ## Properties   

 ## Methods   

   **Parameters:**

     iAction
      The action to be added to the group of actions.

   **Parameters:**

     iAction
      The action to be removed from the group of actions.

   **Parameters:**

     iPosition
      The position of the action to be removed from the group of actions.

   **Parameters:**

     iIndex
      The index or the name of the action to retrieve from
   the group of actions.
   As a numerics, this index is the rank of the action
   in the group.
   The index of the first action in the group is 1, and
   the index of the last action is Count.
   As a string, it is the name you assigned to the action using
   the 

 property. 
   **Returns:** 
    The retrieved action **Example:**
 
 This example retrieves in Obj1 the fifth action
 in the group and in Obj2 the action
 named Valve.
