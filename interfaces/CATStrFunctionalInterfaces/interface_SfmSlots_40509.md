# SfmSlots (Object)

*** Interface to create, remove and access existing slot.***  

 **Role**:  Allows creating,removing and accessing slot object.
 
   **See also:** 
   , , , 

---

 ## Method Index
 
    [**AddSlot**](#AddSlot)
  Creates a New Slot.
 
    [**Item**](#Item)
  Gets existing Slot.
 
    [**RemoveSlot**](#RemoveSlot)
  Removes Existing Slot.

 ## Methods   

   **Parameters:**

     iPenetratedElement
    [in]     Object on which slot will be created(Plate/Profile).
 
     iPenetratingObject
    [in]      Object using which slot will be created(Profile).
 
     iSlotName
    [in]      Slot Name.
 
     iListParameters
    [in]      List of UDF parameters.
 
     oSfmSlot
    [out]      Created Slot.

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example creates a new Slot on Plate.


   **Parameters:**

     iIndex
    [in]     Index of the Slot to be retrieved.  
 
     oSfmSlot
    [out]      The retrieved slot.

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example gets existing slot on a Plate.


   **Parameters:**

     iSfmSlot
    [in]     Slot to be removed.  

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example removes existing slot on a Plate.


---
