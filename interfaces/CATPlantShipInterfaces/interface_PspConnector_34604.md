# PspConnector (Object)

*** Represents connector object.***  

 **Role**: To specify connector behaviors such as
 connect and disconnect.---

 ## Property Index
 
    [**AttrNames**](#AttrNames)
  Returns or Sets Attribute names of the connector.
 
    [**ConnectorName**](#ConnectorName)
  Returns or sets name of the connector.

 ## Method Index
 
    [**Connect**](#Connect)
  Connect the connector to another connector.
 
    [**Disconnect**](#Disconnect)
  DisConnect the connector from another connector.
 
    [**GetAssociatedConnectable**](#GetAssociatedConnectable)
  Get the connectable-owner of this connector.
 
    [**IsCntrConnected**](#IsCntrConnected)
  Query whether the connector has been connected.

 ## Properties   

 ## Methods   

   **Parameters:**

     iCntrToConnect
      the connector to be connected to

   Example:  


   **Parameters:**

     iCntrToDisconnect
      The connector to be disconnected from

   Example:  


   **Parameters:**

     oConnectable
      Connectable owner of this connector

   Example:  


   **Returns:** 
      TRUE if this connector is connected.
 
   Example:  


---
