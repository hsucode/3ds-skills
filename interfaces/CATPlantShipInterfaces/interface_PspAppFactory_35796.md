# PspAppFactory (Object)

*** Represents the application factory.***  

 **Role**: To create, instanciate, delete and query groups,
 logical lines, compartments and parts.---

 ## Method Index
 
    [**CreateGroup**](#CreateGroup)
  Creates a group in the current Product.
 
    [**DeleteCompartment**](#DeleteCompartment)
  Delete a compartment instance.
 
    [**DeleteGroup**](#DeleteGroup)
  Delete a group.
 
    [**DeleteLogicalLine**](#DeleteLogicalLine)
  Delete a logical line instance.
 
    [**DeletePart**](#DeletePart)
    Delete a part.
 
    [**GetCompartment**](#GetCompartment)
  Instanciate a compartment from the catalog into the current Product.
 
    [**GetLogicalLine**](#GetLogicalLine)
  Returns a PspLogicalLine Logical line Instance.
 
    [**ListCompartments**](#ListCompartments)
  Retrieves a list of Compartments in the current Product.
 
    [**ListGroups**](#ListGroups)
  Retrieve a list of Groups in the current Product.
 
    [**ListLogicalLines**](#ListLogicalLines)
  Returns a list of logical lines in the current Product.
 
    [**ListPhysicals**](#ListPhysicals)
  Returns a list of Physical objects in the node.

 ## Methods   

   **Parameters:**

     iCurrentProduct
      The current Product to query.
 
     iGroupType
      Group Startup type.
 
     iGroupID
      Group ID. A default ID will be generated if input is NULL.

   **Returns:** 
      Created Group instance.

   Example:  


   **Parameters:**

     iCompartment
      Compartment to be deleted   

   Example:  


   **Parameters:**

     iGroup
      Group to be deleted.

   Example:  


   **Parameters:**

     iLogicalLine
      Logical Line to be deleted

   Example:  


   **Parameters:**

     iProduct
      Part to be deleted.  

   Example:  


   **Parameters:**

     iCurrentProduct
      The current Product into which a compartment will be instanciated.
 
     iCompartmentID
      Compartment ID to get from the compartment catalog.

   **Returns:** 
      Compartment instance.
 
   Example:  


   **Parameters:**

     iCurrentProduct
      The current Product into which a logical line will be instanciated.
 
     iLogicalLineID
      Logical line ID to get from the logical line catalog.

   **Returns:** 
      Logical line instance.
 
   Example:  


   **Parameters:**

     iCurrentProduct
      The current Product to query.

   **Returns:** 
      A list of Compartmemts
   ( A list of CATIAPspGroup)

   Example:  


   **Parameters:**

     iCurrentProduct
      The current Product to query.. 

   **Returns:** 
        A list of Groups
   ( A list of CATIAPspGroup)

   Example:  


   **Parameters:**

     iCurrentProduct
      The current Product to query.. 

   **Returns:** 
      A list of logical Lines
   (A list of PspLogicalLine)  
 
   Example:  


   **Parameters:**

     iCurrentProduct
      The current Product to query.
 
     iDomainID
      Physical objects that have this domain ID. To get list of all
   in all domains set iDomainID= catPspIDLNone.

   **Returns:** 
      A list of physical objects
   (A list of PspPhysical objects)  
 
   Example:  


---
