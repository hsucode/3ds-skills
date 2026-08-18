# PspPhsyicalProduct (Object)

*** Represents the interface to manage the technological connectors on physical objects.***  

 **Role**: To manage connectors on physical objects.---

 ## Property Index
 
    [**Connectors**](#Connectors)
  Returns a list of Part connectors of the object.

 ## Method Index
 
    [**AddConnector**](#AddConnector)
  Returns the added connector on the object.
 
    [**RemoveConnector**](#RemoveConnector)
  Removes part connector.

 ## Properties   

 ## Methods   

   **Parameters:**

     iuClassFilter
     Connector class type. If null string application default connector class will be used.
 
     iFaceCntr
     A face connector
 
     ieFaceType
     Face connector type
 
     iAlignmentCntr
     An alignment connector
 
     ieAlignType
     Alignment connector type
 
     iClockCntr
     A clock connector
 
     ieClockType
     A clock connector type  

   **Returns:** 
      Part connector added

   Example:  


   **Parameters:**

     iCntrToRemove
      Part connector to be removed

   Example:  


---
