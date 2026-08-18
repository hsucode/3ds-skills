# StiDBItem (Object)

*** Represents the SmarTeam Integration Object, that is to say the Document coming from SmarTeam database.***  

 **Role**: It retrieves SmarTeam Document information. It is managed by . 

   **See also:** 

---

 ## Method Index
 
    [**GetChildren**](#GetChildren)
  Returns both all the Children of the CATIA Document -associated to the CATIAStiDBItem- 
 and their corresponding Link Types with their Father CATIA Document.
 
    [**GetDocument**](#GetDocument)
  Returns the CATIA Document associated to the CATIAStiDBItem -the SmarTeam Integration Object.
 
    [**GetDocumentFullPath**](#GetDocumentFullPath)
  Returns the Full Path of the CATIA Document associated to the CATIAStiDBItem.
 
    [**IsCFOType**](#IsCFOType)
  Returns if the CATIA Document -associated to the CATIAStiDBItem- is a Component File or not.
 
    [**IsRoot**](#IsRoot)
  Returns if the CATIA Document -associated to the CATIAStiDBItem- is a Root.

 ## Methods   

   **See also:** 
   
   **Returns:** 
     This ouptut corresponds to the retrieved CATIAStiDBChildren from the Father CATIAStiDBItem.
 
   Example:  


   **Returns:** 
     This ouptut corresponds to the retrieved CATIA Document.
 
   Example:  


   **Returns:** 
     This ouptut corresponds to the retrieved Full Path of the CATIAStiDBItem.
 
   Example:  


   **Returns:** 
     This ouptut corresponds to the boolean 'oIsCFOType'.
 'oIsCFOType' is True when the CATIAStiDBItem is a Component File, False otherwise.
 
   Example:  


   **Returns:** 
     This ouptut corresponds to the boolean 'oIsRootCFO'.
 
   Example:  


---
