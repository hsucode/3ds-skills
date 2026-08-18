# Merges (Object)

***   Interface to compute CATIAMerges***  

---

 ## Method Index
 
    [**CleanUp**](#CleanUp)
  Performs some clean-up.
 
    [**ComputeMerge**](#ComputeMerge)
  Computes the merge on the selected products.
 
    [**MergeShapeName**](#MergeShapeName)
  Returns the name of the associated shape.

 ## Methods   

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the 3D cut.
 
     iAccuracyForSimplification
      Set this to a non null value to have the simplification activated.
 
     iKeepEdges
      Do you want edges in the result?
 
     iDecoration
      Do you want decorations in the result?

   **Returns:** 
       MergeDocument: Document containing the result.
