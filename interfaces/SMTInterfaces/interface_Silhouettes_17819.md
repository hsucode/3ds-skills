# Silhouettes (Object)

***   Interface to compute Silhouettes.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new Silhouette and adds it to the Silhouettes collection.
 
    [**CleanUp**](#CleanUp)
  Performs some clean-up.
 
    [**ComputeASilhouette**](#ComputeASilhouette)
  Computes a silhouette on the selected products.
 
    [**ComputeASilhouetteWithAReference**](#ComputeASilhouetteWithAReference)
  Computes a silhouette on the selected products, according to a reference product.
 
    [**SilhouetteShapeName**](#SilhouetteShapeName)
  Returns the name of the associated shape.

 ## Methods   

   **Returns:** 
    The created Silhouette 
 **Example:**
 
 The following example creates a Silhouette newSilhouette
 in the Silhouette collection.


   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the silhouette.
 
     iViewPoints
      Array containing the viewpoints (cameras) used to perform the silhouette.
 
     iAccuracy
      Grain value for the voxels.
 
     iAccuracyForSimplification
      Accuracy for simplification of the silhouette. Let it null for no simplification.

   **Returns:** 
       SilhouetteDocument: Document containing the result.

   **Parameters:**

     iGroupOfSelectedProducts
      The selected products on which you want to perform the silhouette.
 
     iReferenceProduct
      Product taken as a reference.
 
     iViewPoints
      Array containing the viewpoints (cameras) used to perform the silhouette.
 
     iAccuracy
      Grain value for the voxels.
 
     iAccuracyForSimplification
      Accuracy for simplification of the silhouette. Let it null for no simplification.

   **Returns:** 
       SilhouetteDocument: Document containing the result.
