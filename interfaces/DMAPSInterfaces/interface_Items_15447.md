# Items (Object)

*** The collection of items related to the current activity.***  

---

 ## Method Index
 
    [**Add**](#Add)
  This method adds the specified item in the current list

    [**AddByAssignmentType**](#AddByAssignmentType)
  This method Assigns the specified item with the specified assignment type

    [**CountByAssignmentType**](#CountByAssignmentType)
  This method returns the Number of items that assocated with the activity with given Assignment Type.
 
    [**Item**](#Item)
  This method returns the idl object Item for the specified item
 identifier.
 
    [**ItemByAssignmentType**](#ItemByAssignmentType)
  This method returns the item assocated with the activity with given Assignment Type.
 
    [**RemoveByAssignmentType**](#RemoveByAssignmentType)
  This method used to unassign the specified item (with the given assignment type) 

 ## Methods   

   **Parameters:**

     iItem
    The item to add

   **Returns:** 
    oitem The item

   **Parameters:**

     iItem
    The item to be assigned
 
     iAssignmentType
    Type of the Assignment (Item to the Process)

   **Returns:** 
    oitem The item

   **Parameters:**

     iAssignmentType
    Type of the Assignment between items & the activity

   **Returns:** 
    oNbItems No. of Items that are assigned to the activity with the given assignment type.

   **Parameters:**

     iIndex
    The item identifier

   **Returns:** 
    oItem The idl item

   **Parameters:**

     iAssignmentType
    Type of the Assignment between item & the activity

   **Returns:** 
    oItem idl item to be returned

   **Parameters:**

     iItem
    The item to be Unassigned
 
     iAssignmentType
    Type of the Assignment (Item to the Process) to be removed

   **Returns:** 
    oitem The item

---
