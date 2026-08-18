# PartComps (Object)

***   Interface to access a CATIAPartComps***  

---

 ## Property Index
 
    [**AddedMaterialPercentage**](#AddedMaterialPercentage)
  Returns the added material percentage.
 
    [**AddedMaterialVolume**](#AddedMaterialVolume)
  Returns the added material volume.
 
    [**RemovedMaterialPercentage**](#RemovedMaterialPercentage)
  Returns the removed material percentage.
 
    [**RemovedMaterialVolume**](#RemovedMaterialVolume)
  Returns the removed material volume.

 ## Method Index
 
    [**Add**](#Add)
  Computes a new comparison between products.

 ## Properties   

 ## Methods   

   **Parameters:**

     iCompAccuracy
    Accuracy of the 3dmaps for the computation.
 
     iDispAccuracy
    Accuracy of the displayed 3dmaps.
 
     iComputationType
    0 : Added with position taken into account  

 1 : Removed with position  

 2 : Added + Removed with positions  

 3 : Added without position  

 4 : Removed without position  

 5 : Added + Removed without positions  

   **Returns:** 
    Created PartComp 
   Example:  


---
