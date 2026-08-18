# AnalysisV4Services (Object)

***   The interface to access a CATIAAnalysisV4Services.***  

 This service provides tools to extract analysis information stored in V4 model and session.  
 
 Note:  The implementation of this API requires specific Licensing:
 V4A product needs to be installed.  
 
 To get access to this service:  


""---

 ## Method Index
 
    [**GetStorageInfo**](#GetStorageInfo)
  Gets V4 External Storage information stored in a model.
 
    [**PrintAssembledSetsInfo**](#PrintAssembledSetsInfo)
  Gets sets list for a model included in a V4 Session.
 
    [**PrintCouplingAnalysisInfo**](#PrintCouplingAnalysisInfo)
  Gets V4 Coupling analysis information.
 
    [**PrintSessionInfo**](#PrintSessionInfo)
  Gets V4 Session information.

 ## Methods   

   **Parameters:**

     iModelPath:
    Path of model file.  
 
     oExternal:
    Storage Path. 
     oPrefix:
    Directory prefix: Something like "D1998124T083802". 

   Example:  


   **Parameters:**

     iSessionPath:
    Path of session file.  
 
     iPrintPath:
    Path where to create the dump file.  
 
     iSubmesh:
    Submesh Number of the modelo.  
 Note that if the file already exists it will be replaced.

   Example:  


   **Parameters:**

     iSessionPath:
    Path of the model file.  
 
     iPrintPath:
    Path where to create the dump file.  
 
     iSubmesh:
    Sub mesh number, the file will dump at the level of this submesh.  
 Note that if file already exists it will be replaced.

   Example:  


   **Parameters:**

     iSessionPath:
    Path of session file.  
 
     iPrintPath:
    Path where to create the dump file.  
 Note that if the file already exists it will be replaced.

   Example:  


---
