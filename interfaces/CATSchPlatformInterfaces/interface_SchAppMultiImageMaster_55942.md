# SchAppMultiImageMaster (Object)

***  Interface to manage the master object in the Multi-Image-Object concept.***  

---

 ## Method Index
 
    [**AppAddImage**](#AppAddImage)
  Add an image for this master object.
 
    [**AppIsOKToCreateImage**](#AppIsOKToCreateImage)
  Check if OK to create an image of this master object.
 
    [**AppListImages**](#AppListImages)
  List the images of this master object.

 ## Methods   

   **Parameters:**

     iImage
      Pointer to the image to link this master to.

   Example:  


   **Parameters:**

     iImageDoc
      Pointer to the document the image is in.
 
     oBYes
      TRUE if this object is valid to be the master of a MIO relationship. 
 
     oNLSFileName
      File name for the NLS messages.
 
     oNLSFileKeyToMessage
      Message key to the application specific diagnostics.

   Example:  


   **Parameters:**

     iLFilter
      A list of image class names for filtering (can be NULL).
 
     oLUKImages
      A list of image pointers (a list of CATIASchAppMultiImage pointers).

   Example:  


---
