# AnalysisImages (Object)

***   The collection of analysis images.***  

 ---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new image and adds it to the analysis image collection.
 
    [**Item**](#Item)
  Returns an analysis image using its index or its name from the analysis images collection.
 
    [**RemoveImage**](#RemoveImage)
  Deletes the Analysis Image from the analysis images collection of the Analysis Set.

 ## Methods   

   **Parameters:**

     iImageName
    The name of the image to create.
 
     iHideExistingImages
    To deactivate or not all the activated images before create the new image.
 
     iShowMesh
    To show or not the mesh image.
 
     iDuplicate
    To duplicate or not the new image, if same image already exists in collection of images.

   **Returns:** 
    The created Analysis Image
 
   Example:  


   **Parameters:**

     iIndex
      The index or the name of the analysis image to retrieve from
   the collection of analysis images.
   This index is the rank of the analysis image in the collection.
   The index of the first analysis image in the collection is 1, and
   the index of the last analysis image is Count.

   **Returns:** 
    The retrieved analysis image
 
   Example:  


   **Parameters:**

     iImageIdentifier
      The index or the name of the analysis image to delete from the Analysis Set.
   Note: The index given is the position of the image in the Analysis Set.
   Note: The name given is the string got from analysisImage.Name
	  If the index or the name specified is not present in the Analysis Set, this method FAILS.
   The index of the first analysis image in the collection is 1, and
   the index of the last analysis image is Count.

   Example:  


---
