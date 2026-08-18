# Shell (Object)

*** Represents the shell shape.***  

 A shell shape is made up of a list of faces to process
 and two thickness parameters.---

 ## Property Index
 
    [**ExternalThickness**](#ExternalThickness)
  Returns the shell external thickness.
 
    [**FacesToRemove**](#FacesToRemove)
  Returns the collection of faces to be removed by the shell process.
 
    [**InternalThickness**](#InternalThickness)
  Returns the shell internal thickness.

 ## Method Index
 
    [**AddFaceToRemove**](#AddFaceToRemove)
  Adds a new face to those to be removed by the shell process.
 
    [**AddFaceWithDifferentThickness**](#AddFaceWithDifferentThickness)
  Adds a new face to be thicken with different offset values.
 
    [**RemoveFaceWithDifferentThickness**](#RemoveFaceWithDifferentThickness)
  Removes an existing face from those to be thicken with different 
 offset values by the shell process.
 
    [**SetVolumeSupport**](#SetVolumeSupport)
  Set the Support Volume of the faces to modify during Shell operation.
 
    [**WithdrawFaceToRemove**](#WithdrawFaceToRemove)
  Withdraws an existing face from those to be removed
 by the shell process.

 ## Properties   

 **Example:**
 The following example returns in extThick
 the external thickness of the shell firstShell:


 **Example:**
 The following example returns in list the faces
 to be removed from the shell firstShell:


 **Example:**
 The following example returns in intThick
 the internal thickness of the shell firstShell:


 ## Methods   

   **Parameters:**

     iFaceToRemove
      The face to be removed  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds the new face face
 to be removed in the shell firstShell:


   **Parameters:**

     iFaceToThicken
      The face to be thicken with different offset values  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds the new face face
 to be thicken with different offset values 
 in the shell firstShell:


   **Parameters:**

     iFaceToRemove
      The face to be removed from the shell specifications  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example removes the face face from the list
 of faces in the shell firstShell:


   **Parameters:**

     iFaceToWithdraw
      The face to be withdrawn from the shell  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example removes the face face from the list of
 faces in the shell firstShell:


---
