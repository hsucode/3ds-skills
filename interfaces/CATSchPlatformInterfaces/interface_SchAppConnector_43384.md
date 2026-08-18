# SchAppConnector (Object)

***  Manage a schematic connector.***  

---

 ## Method Index
 
    [**AppConnect**](#AppConnect)
  Connect to an input connector.
 
    [**AppConnectBranch**](#AppConnectBranch)
  Connect to an input connector for Branch.
 
    [**AppDisconnect**](#AppDisconnect)
  Disconnect from an input connector.
 
    [**AppGetAssociatedConnectable**](#AppGetAssociatedConnectable)
  Find the application object that owns this connector.
 
    [**AppIsCntrConnected**](#AppIsCntrConnected)
  Query whether the connector has been connected.
 
    [**AppListCompatibleTypes**](#AppListCompatibleTypes)
  Find all the class types of connector that are compatible with
 this connector for connections.
 
    [**AppListConnections**](#AppListConnections)
  Find all the connections that include this connector.
 
    [**AppOKToNoShowConnectedCntr**](#AppOKToNoShowConnectedCntr)
  Query whether it is OK to no show the connector after it is connected.

 ## Methods   

   **Parameters:**

     iCntrToConnect
      A schematic connector object to connect to
 
     oConnection
      Connection created

   Example:  


   **Parameters:**

     iCntrToConnect
      A schematic connector object to connect to
 
     oConnection
      Connection created

   Example:  


   **Parameters:**

     iCntrToDisconnect
      A schematic connector object to disconnect from

   Example:  


   **Parameters:**

     oConnectable
      An application object that the connector belongs to.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is connected

   Example:  


   **Parameters:**

     oLCntrCompatClassTypes
      A list of all the class types of connectors that are compatible
   with this connector for connections.

   Example:  


   **Parameters:**

     oLCntnClassFilter
      A list of all the class types for filtering the output connection
   list.
 
     oLConnections
      A list of connections that include this connector
   (members are CATISchAppConnection interface pointers).

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to no show.

   Example:  


---
