# SchGRR (Object)

***  Manage the graphical representation of a schematic object.***  

---

 ## Method Index
 
    [**GetGRRName**](#GetGRRName)
  Get current name of the GRR.
 
    [**GetSchCntrOwners**](#GetSchCntrOwners)
  Get the schematic objects that own this connector graphic representation.
 
    [**GetSchObjOwner**](#GetSchObjOwner)
  Get the schematic object that owns this graphic representation.
 
    [**ListConnectedGRRs**](#ListConnectedGRRs)
  Get a list of graphical objects that connects
 to this graphic representation.
 
    [**SetGRRName**](#SetGRRName)
  Set current name of the GRR.

 ## Methods   

   **Parameters:**

     oGRRName
      The name of this GRR. A component can be associated with more than one GRRs.
   Each GRR is identified by a specific name. Valid names are specified 
   by the application when building the component. Every component should have
   a GRR named "Primary". The GRR by this name is used in the catalog.

   Example:  


   **Parameters:**

     oCntrOwner.
      A schematic connector that owns this connector graphic representation.
 
     oGRROwner
      A component or route graphic representation that owns this
   connector graphic representation.

   Example:  


   **Parameters:**

     oGRROwner
      A schematic object that owns this graphic representation.

   Example:  


   **Parameters:**

     iGRROwner
      A CATISchAppConnectable that owns this graphic representation. In
   the case of GRRCntr (this object), iGRROwner is the owner
   **of the owner** of this graphic.
 
     oLCntrClassFilter
      A list of all the class types for filtering the output application
   objects list.
 
     oLCntbleGRRs
      A list of GRRs connected to this GRR.
   (members are CATISchGRR interface pointers). 
 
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

     iGRRName
      The name of this GRR to be set. 

   Example:  


---
