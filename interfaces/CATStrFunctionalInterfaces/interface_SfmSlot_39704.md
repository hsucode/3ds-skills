# SfmSlot (Object)

*** Interface to Get and Set inputs to existing Slot.***  

 **Role**:  Allows managing (mainly retreiving parameters)Slots.
 
   **See also:** 
   , , , 

---

 ## Method Index
 
    [**GetCntnDetailName**](#GetCntnDetailName)
  Gets the name of the UDF used for creating the slot.
 
    [**GetCntnDetailParameters**](#GetCntnDetailParameters)
  Gets the Information on Existing Slot.
 
    [**GetConnectionCoordinate**](#GetConnectionCoordinate)
  Gets thelocation of existing slot.
 
    [**GetMasterObject**](#GetMasterObject)
  Gets the Penetrating Element used in the creation of the Slot.
 
    [**GetSlaveObject**](#GetSlaveObject)
  Gets the Penetrated Element used in the creation of the Slot.
 
    [**SetSlaveObject**](#SetSlaveObject)
  Sets/Replaces the Penetrated Element used in the creation of the Slot.
 
    [**UpdateConnectionsSet**](#UpdateConnectionsSet)
  Updates the Connection Set.

 ## Methods   

   **Parameters:**

     oUDFName
    [in]      Name of the UDF.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This example gives the name of the UDF used in creating the slot.


   **Parameters:**

     oListOfSlotParameters
    [out]      List of SfmConnectionParameters.
 
     oListOfParameterNames
    [out]      List of Parameter Names set.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This retrieves the Parameter List and Parameter Names and checks values assigned to these parameters.


   **Parameters:**

     oCoordinate
    [out]      The Coordinates.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 The example retrieves slot Coordinates defined on start end.


   **Parameters:**

     oPenetratingObject
    [out]      The retrieved element(Profile).

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example gets the Master Object.


   **Parameters:**

     oPenetratedObject
    [out]      The retrieved element(Plate/Profile).

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example gets the Slave Object.


   **Parameters:**

     iSlaveObject
    [in]      The retrieved element(Plate/Profile).

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This example sets the Slave Object.


   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 The example Updates the Connection Set.


---
