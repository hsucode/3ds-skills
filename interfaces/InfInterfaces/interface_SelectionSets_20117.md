# SelectionSets (Object)

***   Interface to manage the Selection Sets in a document.***  

---

 ## Method Index
 
    [**AddCSOIntoSelectionSet**](#AddCSOIntoSelectionSet)
    Adds CSO's content in a Selection Set.
 
    [**CreateSelectionSet**](#CreateSelectionSet)
    Creates a new Selection Set.
 
    [**DeleteSelectionSet**](#DeleteSelectionSet)
    Deletes a Selection Set.
 
    [**GetListOfSelectionSet**](#GetListOfSelectionSet)
    Retrieves the list of Selection Sets in the document.
 
    [**PutSelectionSetIntoCSO**](#PutSelectionSetIntoCSO)
    Puts Selection Set's content in the CSO.
 
    [**RenameSelectionSet**](#RenameSelectionSet)
    Renames a Selection Set.

 ## Methods   

   **Parameters:**

     iSelSetName
         The name of the Selection Set in wich the CSO has to be added.

   **Returns:** 
         The error code of function :
  
    - S_OK if the content of the CSO is added
    - E_FAIL if the content of the CSO  is not added

   **Parameters:**

     iSelSetName
         The name of Selection Set to create.

   **Returns:** 
         The error code of function :
   
      -  S_OK if the Selection Set is created 
      -  E_FAIL if a problem occurred 

   **Parameters:**

     iSelSetName
         The Selection Set to delete. 

   **Returns:** 
         The error code of function :
   
        -  S_OK if the method succeeded
        -  E_FAIL if a problem occurred 

   **Parameters:**

     oListOfSelectionSet
         The list of Selection Sets in the document

   **Returns:** 
         The error code of function :
  
    - S_OK if the method succeeded
    - E_FAIL if an error occurred

   **Parameters:**

     iSelSetName
         The name of the Selection Set to put in the CSO.

   **Returns:** 
         The error code of function :
  
    - S_OK if the content of the Selection Set is added in the CSO
    - E_FAIL if the content of the Selection Set is added in the CSO

   **Parameters:**

     iOldSelSetName
         The original name of the Selection Set.
   
     iNewSelSetName
         The new name of the Selection Set.

   **Returns:** 
         The error code of function :
  
    - S_OK if the name is changed
    - E_FAIL if the name is not changed

---
