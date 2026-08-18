# SchCompConnector (Object)

***  Manage the connectors of a schematic component.***  

---

 ## Method Index
 
    [**AddConnector**](#AddConnector)
  Add a connector.
 
    [**AddDynamicConnector**](#AddDynamicConnector)
  Add a dynamic connector.
 
    [**RemoveConnector**](#RemoveConnector)
  Remove a connector.

 ## Methods   

   **Parameters:**

     iClassType
       Class type of the connector to be added.
 
     iGRR
      The graphical image of the component to add the connector to.
   If NULL, connector will be added to all representations.
 
     iDb2CntrPosition
      The position of the connector (optional, it could be NULL).
 
     oNewSchCntr
      The new Schematic Connector object created.

   Example:  


   **Parameters:**

     iClassType
       Class type of the connector to be added.
 
     iGRR
      The graphical image of the component to add the connector to.
   If NULL, connector will be added to all representations.
 
     iDb2CntrPosition
      The position of the connector (optional, it could be NULL).
 
     oNewSchCntr
      The new Schematic Connector object created.

   Example:  


   **Parameters:**

     iCntrToRemove
       The schematic connector object to be removed 
 
     iGRR
      The graphical image of the component to remove the connector from.
   If NULL, connector will be removed from all representations.

   Example:  


---
