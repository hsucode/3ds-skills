# PspWorkbench (Object)

*** Represents the PspWorkbench.***  

 **Role**: To manage application and Psp interface handlers.
 From this object all the queries for lists of Distributive system (PSP) objects can be made. 
 Furthermore,  all the interface handles can be obtained through this interface.
---

 ## Method Index
 
    [**ExportProperties**](#ExportProperties)
  This method extracts property values of the current document to an output XML file.
 
    [**GetApplication**](#GetApplication)
  Returns the PspApplication associated with the input ApplicationID.
 
    [**GetInterface**](#GetInterface)
  Returns specific interface handle on a given object.

 ## Methods   

   **Parameters:**

     iDocumentToExportFrom
      Documennt to export from
 
     iXMLOutputFileName
      The file name to output the data to.

   Example:  


   **Parameters:**

     CatPspIDLApplicationID
      Application ID to get.  
 
     oApplication
      PspApplication handle found.

   Example:  


   **Parameters:**

     iInterfaceName
      interface name to search for ("CATIAxxxx")
 
     iObject
      The object to search for the required interface.

   **Returns:** 
       Interface handle found
 
   Example:  


---
