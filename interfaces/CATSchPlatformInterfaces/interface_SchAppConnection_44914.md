# SchAppConnection (Object)

***  Manage a schematic connection.***  

---

 ## Method Index
 
    [**AppAddConnector**](#AppAddConnector)
  Add a connector.
 
    [**AppListConnectables**](#AppListConnectables)
  Find all the application object connected to this connection through
 their connectors.
 
    [**AppListConnectors**](#AppListConnectors)
  Find all the connectors included in this connection.
 
    [**AppRemoveConnector**](#AppRemoveConnector)
  Remove a connector.

 ## Methods   

   **Parameters:**

     iCntrToAdd
      The Application Connector to be added to the 
   connection

   Example:  


   **Parameters:**

     oLCntrClassFilter
      A list of all the class types for filtering the output application
   objects list.
 
     oLCntbles
      A list of application objects connected to this connection.
   (members are CATISchAppConnectable interface pointers). 
 
     oLCntrs
      A list of connectors through which this connection is made.
   (members are CATISchAppConnector interface pointers).

   Example:  


   **Parameters:**

     oLCntrClassFilter
      A list of all the class types for filtering the output connector
   list.
 
     oLCntrs
      A list of connectors included in this connection.
   (members are CATISchAppConnector interface pointers).

   Example:  


   **Parameters:**

     iCntrToRemove
       The Application Connector to be removed 

   Example:  


---
