# PathESSRessourcesSettingAtt (Object)

***   The interface to access a CATIAPathESSRessourcesSettingAtt.***  

---

 ## Property Index
 
    [**ResolvedSectionsPath**](#ResolvedSectionsPath)
  Returns or sets the ResolvedSectionsPath parameter.
 
    [**SectionsCatalogPath**](#SectionsCatalogPath)
  Returns or sets the SectionsCatalogPath parameter.
 
    [**ThicknessListPath**](#ThicknessListPath)
  Returns or sets the ThicknessListPath parameter.

 ## Method Index
 
    [**GetResolvedSectionsPathInfo**](#GetResolvedSectionsPathInfo)
   Retrieves environment informations for the ResolvedSectionsPath parameter.
 
    [**GetSectionsCatalogPathInfo**](#GetSectionsCatalogPathInfo)
   Retrieves environment informations for the SectionsCatalogPath parameter.
 
    [**GetThicknessListPathInfo**](#GetThicknessListPathInfo)
   Retrieves environment informations for the ThicknessListPath parameter.
 
    [**SetResolvedSectionsPathLock**](#SetResolvedSectionsPathLock)
  Locks or unlocks the ResolvedSectionsPath parameter.
 
    [**SetSectionsCatalogPathLock**](#SetSectionsCatalogPathLock)
  Locks or unlocks the SectionsCatalogPath parameter.
 
    [**SetThicknessListPathLock**](#SetThicknessListPathLock)
  Locks or unlocks the ThicknessListPath parameter.

 ## Properties   

 ## Methods   

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     ioAdminLevel
            
If the parameter is locked, AdminLevel gives the administration
       level that imposes the value of the parameter.
	   
If the parameter is not locked, AdminLevel gives the administration
       level that will give the value of the parameter after a reset.
 
     ioLocked
         Indicates if the parameter has been locked.

   **Returns:** 
          Indicates if the parameter has been explicitly modified or remain
      to the administrated value.

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

   **Parameters:**

     iLocked
   	the locking operation to be performed
	**Legal values**:
	  
TRUE :   to lock the parameter.
 	  
FALSE:   to unlock the parameter.

---
