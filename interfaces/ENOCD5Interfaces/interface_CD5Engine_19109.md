# CD5Engine (Object)

*** Represents the ENOVIA V6 Integration Engine, that is to say the entry point to the CATIA/ENOVIA V6 Integration.***  

It allows end user to realize the following operations : connection and disconnection
 to ENOVIA V6 Integration, creation of ENOVIA V6 Integration IDs (CD5ID) and Structures (CD5Strcture), and 
 opening of the corresponding objects in different modes.
   
Note that all operations performed from this interface are the same as operations available in the  
 ENOVIA V6 menu in CATIA, unless most of them are executed without panel.

   Example:  

 
   **See also:** 
   , 

---

 ## Property Index
 
    [**ExpandMode**](#ExpandMode)
  Returns (gets) or sets the value of the Open option "Expand Mode".
 
    [**IncludeAllChildren**](#IncludeAllChildren)
  Returns (gets) or sets the value of the Open option "Open With".
 
    [**RelatedDesigns**](#RelatedDesigns)
  Returns (gets) or sets the value of the Open option "Related Designs".

 ## Method Index
 
    [**Connect**](#Connect)
  Connects to ENOVIA V6.
 
    [**Disconnect**](#Disconnect)
  Disconnects from ENOVIA V6.
 
    [**GetIDFromTNR**](#GetIDFromTNR)
  Creates a ENOVIA V6 Integration ID (CD5ID) from a Major Object thanks to its Type, Name and Revision.
 
    [**GetIDFromTNRV**](#GetIDFromTNRV)
  Creates a ENOVIA V6 Integration ID (CD5ID) from a Minor Object thanks to its Type, Name, Revision and Version.
 
    [**GetStructure**](#GetStructure)
  Creates a Structure from a ENOVIA V6 Object identified by its CD5ID, in the purpose of a future Partial Open.
 
    [**InteractiveOpen**](#InteractiveOpen)
  Launches the Interactive ENOVIA V6 Open Command and performs the search with the input CD5ID.
 
    [**IsConnected**](#IsConnected)
  Returns if end user is connected to ENOVIA V6 (True) or not (False).
 
    [**Open**](#Open)
  Opens a ENOVIA V6 Object in CATIA thanks to its previously created CD5ID, and returns the created Document.
 
    [**PartialOpen**](#PartialOpen)
  Opens partially a ENOVIA V6 Object in CATIA thanks to its previously created CD5Structure, and returns the created Document.

 ## Properties   

   **Throws:** 
    
 -1641847650 : Connection to ENOVIA V6 is necessary to intialize this option.

   Example:  


   **Throws:** 
    
 -1641847650 : Connection to ENOVIA V6 is necessary to intialize this option.

   Example:  


 ## Methods   

   **Parameters:**

     iUserName
    The Login name of the end user, who wants to connect to ENOVIA V6.
 
     iUserPassword
    The associated Password of this end user.
 
     iSecurityContext
    The security context the end user wants to use (if empty, the API will first try to connect without security context then try again with the default one).

   **Throws:** 
    
 -1867244384 : The Document Location setting is incorrect.
 -1878815075 : Invalid Password.
 -1803748693 : Another user is already logged in.

   Example:  


   **Parameters:**

     iType
    The type of the ENOVIA V6 Object.
 
     iName
    The name of the ENOVIA V6 Object.
 
     iRevision
    The revision of the ENOVIA V6 Object.

   **Returns:** 
    The created CD5ID.

   Example:  


   **Parameters:**

     iType
    The type of the ENOVIA V6 Object.
 
     iName
    The name of the ENOVIA V6 Object.
 
     iRevision
    The revision of the ENOVIA V6 Object.
 
     iVersion
    The version of the ENOVIA V6 Object.

   **Returns:** 
    The created CD5ID.

   Example:  


   **Parameters:**

     iCD5ID
    The CD5ID of the ENOVIA V6 Object, candidate for a partial open.

   **Returns:** 
    The created CD5Structure.

   Example:  


   **Parameters:**

     iCD5ID
    The ENOVIA V6 ID of the Object to open in CATIA.

   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.

   Example:  


   **Parameters:**

     iCD5ID
    The ENOVIA V6 ID of the Object to open in CATIA.

   **Returns:** 
    The created Document.
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.
 -1871171370 : Failed to get details of design objects.

   Example:  


   **Parameters:**

     iCD5Structure
    The Structure of the Object to open in CATIA.

   **Returns:** 
    The created Document.
 
   **Throws:** 
    
 -1697450280 : CATIA is not connected to ENOVIA V6.
 -1871171370 : Failed to get details of design objects.

   Example:  


---
