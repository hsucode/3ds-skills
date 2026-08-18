# SfmOperationFactory (Object)

*** Gets the Operation Factory.***  

Example:

 This Example Retrieves SfmOperationFactory from Part.

 ---

 ## Method Index
 
    [**GetAvailableSlotsFromCatalog**](#GetAvailableSlotsFromCatalog)
  Gets the list of available Slots from catalog for a given Profile(Stiffener/Member).
 
    [**GetEndcutManager**](#GetEndcutManager)
  Gets the Endcut Manager.
 
    [**GetSlotParameters**](#GetSlotParameters)
  Gets the Slot Parameters and Names for a slot from catalog.

 ## Methods   

   **Parameters:**

     iSfmProfile
    [in]     The given profile.
 
     oListofSlotNames
    [out]   The List of Slots available.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example retrieves the list of avaliable Slots.


   **Parameters:**

     oSfmEndcutManager
    [out]   The retrieved Manager.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example retrieves the Endcut Manager from the Factory.


   **Parameters:**

     iSfmProfile
    [in]     The given profile.
 
     iSlotName
    [in]   Name of the Slot.
 
     oListSlotParameters
    [out]   The Slot UDF Parameters with deafult values.
 
     oListSlotParamNames
    [out]   Slot Parameter Names.

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example retrieves Parameters for Slot.


---
