# SchAppConnectable (Object)

***  Represents an application object that can be connected to others.***  

---

 ## Method Index
 
    [**AppAddConnector**](#AppAddConnector)
  Add a connector.
 
    [**AppGetReferenceName**](#AppGetReferenceName)
  Get the reference name of a connectable.
 
    [**AppListConnectables**](#AppListConnectables)
  Find all the application objects connected to this object through
 their connectors.
 
    [**AppListConnectors**](#AppListConnectors)
  Find all the connectors of this application object.
 
    [**AppListValidCntrTypes**](#AppListValidCntrTypes)
  List the valid application connector types allowed to be created.
 
    [**AppRemoveConnector**](#AppRemoveConnector)
  Remove a connector.
 
    [**AppSetReferenceName**](#AppSetReferenceName)
  Set the reference name of a connectable.

 ## Methods   

   **Parameters:**

     iClassType
       Class type of the connector to be added.
 
     oNewAppCntr
      The new Application Connector object created.

   Example:  


   **Parameters:**

     oReferenceName
      The name of the reference

   Example:  


   **Parameters:**

     oLCntrClassFilter
      A list of all the class types for filtering the output application
   objects list.
 
     oLCntbles
      A list of application objects connected to this object.
   (members are CATISchAppConnectable interface pointers). 
 
     oLCntrsOnThisObj
      A list of connectors on this object through which 
   the connection is made.
   (members are CATISchAppConnector interface pointers).
 
     oLCntrsOnConnected
      A list of connectors on the connected objects through which 
   the connection is made.
   (members are CATISchAppConnector interface pointers).
   Members in this list corresponds to those in oLCntrsOnThisObj in
   making the corresponding connections.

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

     oLValidCntrTypes
      A list of connector class types allowed.

   Example:  


   **Parameters:**

     iCntrToRemove
       The application connector object to be removed 

   Example:  


   **Parameters:**

     iReferenceName
      The name of the reference

   Example:  


---
