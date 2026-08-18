# SchSession (Object)

***  Represents a schematic session.***  

---

 ## Method Index
 
    [**CreateDocument**](#CreateDocument)
  Create a document with Schematic context.
 
    [**GetCurrentApplicationID**](#GetCurrentApplicationID)
  Get the current application ID.
 
    [**GetCurrentDocument**](#GetCurrentDocument)
  Get the current document.
 
    [**GetSchExtContainer**](#GetSchExtContainer)
  Get the schematic container (e.
 
    [**SetCurrentApplicationID**](#SetCurrentApplicationID)
  Set the current application ID.
 
    [**SetCurrentDocument**](#SetCurrentDocument)
  Set the current document.

 ## Methods   

   **Parameters:**

     iDocType
      Document type, if NULL "Product" is assumed. These are the types
   shown in the File+New list
 
     iBInteractive
      If TRUE, document is created in interactive session with editor
 
     oNewDoc
      Document created.

   Example:  


   **Parameters:**

     oApplicationID
      Application ID

   Example:  


   **Parameters:**

     oCurDoc
      Pointer to current document.  DO NOT NEED TO RELEASE OUTPUT POINTER.

   Example:  


   **Parameters:**

     iDoc
      Document in the session to retreive the container from
 
     oContainer
       Schematic container
   shown in the File+New list

   Example:  


   **Parameters:**

     iApplicationID
      Application ID

   Example:  


   **Parameters:**

     iCurDoc
      Pointer to current document.

   Example:  


---
