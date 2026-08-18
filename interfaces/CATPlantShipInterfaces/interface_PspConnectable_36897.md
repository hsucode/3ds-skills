# PspConnectable (Object)

*** Represents an Interface to manage object behaviors in making connections.***  

 **Role**: To specify object behaviors such as
 adding a connector and removing a connector.---

 ## Property Index
 
    [**Connectors**](#Connectors)
  Returns a list of connectors of the object.
 
    [**ValidConnectorTypes**](#ValidConnectorTypes)
  Returns a list of Valid connector types on this object.

 ## Method Index
 
    [**GetConnectorByName**](#GetConnectorByName)
   
 Retrieves a connector with the given name.
 
    [**ListConnectables**](#ListConnectables)
  Retrieve a list of connectors of the object.

 ## Properties   

 ## Methods   

   **Parameters:**

     iConnectorName
      Connector name to look for.

   **Returns:** 
       Connector with given name.
 
   Example:  


   **Parameters:**

     iuClassFilter
     Class filter list. If iuClassFilter is an empty list then it will get
  connectors for all the application connector types.
 
     oLCntbles
     a list of CATIAPspConnectable  objects that connect this object
 
     oLCntrsOnThisObj
     a list of connectors on "this" object in the connections
   ( A list of CATIAPspConnector)
 
     oLCntrsOnConnected
     a list of connectors on the other objects that the member of the 
  former list is connected to (positions in oLCntrsOnThisObj and 
  oLCntrsOnConnected corresponds to each other)
   ( A list of CATIAPspConnector)

   Example:  


---
