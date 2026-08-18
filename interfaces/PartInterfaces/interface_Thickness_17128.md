# Thickness (Object)

*** Represents the thickness shape.***  

 The thickness shape is made up of a collection of faces to process
 and an offset parameter.---

 ## Property Index
 
    [**FacesToThicken**](#FacesToThicken)
  Returns the collection of faces to be thickened.
 
    [**Offset**](#Offset)
  Returns the thickness offset.

 ## Method Index
 
    [**AddFaceToThicken**](#AddFaceToThicken)
  Adds a new face to be thickened.
 
    [**AddFaceWithDifferentThickness**](#AddFaceWithDifferentThickness)
  Adds a new face to thicken with a different offset value.
 
    [**RemoveFaceWithDifferentThickness**](#RemoveFaceWithDifferentThickness)
  Removes an existing thickened face.
 
    [**SetVolumeSupport**](#SetVolumeSupport)
  Set support of Thickness feature.
 
    [**WithdrawFaceToThicken**](#WithdrawFaceToThicken)
  Withdraws an existing thickened face.

 ## Properties   

 **Example:**
 The following example returns in list the list of faces of
 the thickness firstThickness:


 **Example:**
 The following example returns in offset the offset of
 the thickness firstThickness:


 ## Methods   

   **Parameters:**

     iFaceToThicken
      The new face to process  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds the new face face
 to thicken for the thickness firstThickness:


   **Parameters:**

     iFaceToThicken
      The new face to process  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds the new face face
 to thicken with a different offset value
 for the thickness firstThickness:


   **Parameters:**

     iFaceToRemove
      The face to remove  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example removes the existing face thickened
 face from the thickness firstThickness:


   **Parameters:**

     iFaceToWithdraw
      The face to withdraw  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example withdraws the existing face thickened
 face from the thickness firstThickness:


---
