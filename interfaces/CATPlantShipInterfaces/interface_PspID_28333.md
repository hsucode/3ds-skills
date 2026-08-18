# PspID (Object)

*** Represents the interface to generate and set IDs for the Distributive System Objects.***  

 **Role**: This is the interface for Plant Ship object ID generation.---

 ## Method Index
 
    [**GenAndPutID**](#GenAndPutID)
  Returns the Generated ID with the sequence number and is stored on the object.
 
    [**GenAndPutIDNoGenSeqNum**](#GenAndPutIDNoGenSeqNum)
  Generates ID without the sequence number and is stored on the object.
 
    [**GenIDNoGenSeqNum**](#GenIDNoGenSeqNum)
  Generates ID without the sequence number( if not set previously) and is not stored on the object.
 
    [**GetID**](#GetID)
  Gets ID for the object.
 
    [**GetLocalID**](#GetLocalID)
  Retrieves local ID of the object.
 
    [**IsIDGenerated**](#IsIDGenerated)
  Checks if the ID on the object is generated( based on the ID Schema).
 
    [**SetID**](#SetID)
  Sets ID for the object.

 ## Methods   

   **Returns:** 
      ID generated
 
   Example:  


   **Returns:** 
      ID generated
 
   Example:  


   **Parameters:**

     oGeneratedID
      ID generated

   Example:  


   **Returns:** 
      ID of the object.
 
   Example:  


   **Returns:** 
      Local ID generated
 
   Example:  


   **Parameters:**

     oBIsGenerated
      TRUE if ID is generated from the ID schema

   Example:  


   **Parameters:**

     oID
      ID to be set.

   Example:  


---
