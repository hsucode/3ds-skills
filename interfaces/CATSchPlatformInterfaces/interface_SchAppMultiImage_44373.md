# SchAppMultiImage (Object)

***  Interface to manage the image object in the Multi-Image-Object concept.***  

---

 ## Method Index
 
    [**AppGetMasterDocument**](#AppGetMasterDocument)
  Get the document where the master of this image object resides.
 
    [**AppGetMasterObject**](#AppGetMasterObject)
  Get the master object of this image.
 
    [**AppIsUpToDate**](#AppIsUpToDate)
  Check if the image object is up-to-date.
 
    [**AppUpdate**](#AppUpdate)
  Update the image object.

 ## Methods   

   **Parameters:**

     oDocument
      Pointer to the document.
 
     oDocumentName
      Name of the document containing the master.
	
     oSymbolicLinkName
      Name of the symbolic link.

   Example:  


   **Parameters:**

     oMasterImage
      Pointer to the master object.

   Example:  


   **Parameters:**

     oStatus
      Status of the image object.

   Example:  


   **Parameters:**

     iMasterImage
      This is an optional input. 
   Not NULL - the application has a handle on the master to update 
   this image (for example in DSA application, the application will 
   make sure the ID of this image is the same as the input master).
   NULL - the application will find the master based on the specific way
   it models the MIO concept.
 Sample case: the application will make sure the ID of this image is the same as the input master.
 
     oImage
      Pointer to a new image object created if existing image object has to be
   replaced during the update process.
   This pointer is NULL if the image object is not replaced.

   Example:  


---
