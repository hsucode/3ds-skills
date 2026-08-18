# CD5EngineV6R2015 (Object)

*** Represents the ENOVIA V6 Integration Engine, that is to say the entry point to the CATIA/ENOVIA V6 Integration.***  

It allows end user to realize the various operations like ENOVIA New
   
Note that all operations performed from this interface are the same as operations available in the  
 ENOVIA V6 menu in CATIA, unless most of them are executed without panel.

   Example:  


---

 ## Property Index
 
    [**TemplateTypes**](#TemplateTypes)
  Returns (gets) the list of all "Template Types".

 ## Method Index
 
    [**GetIDFromPhysicalID**](#GetIDFromPhysicalID)
  Returns CD5ID  of the object for the given PhysicalID.
 
    [**GetIDsFromPhysicalIDs**](#GetIDsFromPhysicalIDs)
  Returns CD5IDs  of the objects for the given PhysicalIDs.
 
    [**GetProperties**](#GetProperties)
  Returns a collection of all the ENOVIA V6 properties for a given Object defined by Type, Name, Revision & Version.
 
    [**GetPropertiesOfDocument**](#GetPropertiesOfDocument)
  Returns a collection of all the ENOVIA V6 properties for a given ENOVIA object.
 
    [**GetPropertiesOfEmbeddedComponent**](#GetPropertiesOfEmbeddedComponent)
  Returns a collection of all the ENOVIA V6 properties for a given Embedded Component.
 
    [**NewFrom**](#NewFrom)
  Creates a new object from given template.

 ## Properties   

 ## Methods   

   **Parameters:**

     iPhysicalID
    Physical ID of the object

   **Returns:** 
    The created CD5ID of the object
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.

   Example:  


   **Parameters:**

     iPhysicalIDs
    Physical IDs of the objects

   **Returns:** 
    The created CD5ID array of the objects
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.

   Example:  


   **Parameters:**

     iENOIACD5ID
    The ENOIACD5ID object id representing ENOVIA V6 Object which is to be explored.

   **Returns:** 
    The collection of properties of the ENOVIA object passes as iENOIACD5ID
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.
 -1691273589 : Invalid object type
 -1857112104 : Name or Type Empty

   Example:  


   **Parameters:**

     iCATIADocument
    The document representing ENOVIA V6 Object which is to be explored.

   **Returns:** 
    The collection of properties of the ENOVIA object passes as iCATIADocument
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.

   Example:  


   **Parameters:**

     iCATIADocument
    The document representing ENOVIA V6 Object in which the target embedded component resides.
 
     iEmbeddedComponentName
    Name of the embedded component to be explored.

   **Returns:** 
    The collection of properties of the embedded component passed as input
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.

   Example:  


   **Parameters:**

     iCD5Template
    The Template object from which we want to create a new object.
 
     iName
    The name for the new object.
 
     iType
    The ENOVIA type for the new object.

   **Returns:** 
    The created Document.
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.
 -1782306828 : Template object is assigned more than one file.
 -1774688310 : Template object is not assigned any file.
 -1866082326 : File of same name as that of file attached to Template object is present on checkout directory.
 -1739257732 : The name for the new object contains unsupported characters.
 -1706631745 : An object with the same name as that of new object is already present in ENOVIA.
 -1844336441 : File of same name as that of new object is already present on checkout directory.

   Example:  


---
