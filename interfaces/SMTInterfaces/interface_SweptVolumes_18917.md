# SweptVolumes (Object)

***   Interface to compute swept volumes.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new SweptVolume and adds it to the SweptVolumes collection.
 
    [**AddFromSweptAble**](#AddFromSweptAble)
  Creates a new SweptVolume and adds it to the SweptVolumes collection.
 
    [**CleanUp**](#CleanUp)
  Cleans up.
 
    [**ComputeASweptVolume**](#ComputeASweptVolume)
  Computes a swept volume.
 
    [**ComputeASweptVolumeFromReplay**](#ComputeASweptVolumeFromReplay)
  Computes a swept volume.
 
    [**ComputeASweptVolumeFromSweptable**](#ComputeASweptVolumeFromSweptable)
  Computes a swept volume.
 
    [**ComputeSweptVolumes**](#ComputeSweptVolumes)
  Computes a swept volume, from a replay or a track.
 
    [**ComputeSweptVolumesFromReplay**](#ComputeSweptVolumesFromReplay)
  Computes a swept volume from a replay.
 
    [**ComputeSweptVolumesFromSweptable**](#ComputeSweptVolumesFromSweptable)
  Computes a swept volume from a track.
 
    [**SetSilhouette**](#SetSilhouette)
  Adds the possibility to make a silhouette before the swept volume
 
    [**SetSpatialSplit**](#SetSpatialSplit)
  Adds the possibility to parallelize swept&wrapping after a spatial split.

 ## Methods   

   **Returns:** 
    The created SweptVolume 
 **Example:**
 
 The following example creates a SweptVolume newSweptVolume
 in the SweptVolume collection.


   **Returns:** 
    The created SweptVolume

   **Returns:** 
    The created SweptVolume

   **Returns:** 
    The created SweptVolume

   **Returns:** 
    The created SweptVolume

   **Parameters:**

     iReplay
      Replay on which we perfom the swept volume. Can be NULL.
 
     iSweptAble
      Track (or any other thing that implements CATISweptAble) on which we perfom the swept volume. Can be NULL.
 
     iProductsToSwept
      Selection of products to sweep.
 
     iProductReference
      Product taken as a reference.
 
     iLODMode
      Do we want levels of details or not?
 
     iAccuracy
      Filtering positions parameter.
 
     iPerformWrapping
      Do we perform a wrapping?
 
     iPerformSimplif
      Do we perform a simplification?
 
     iWrappingGrain
      Grain for wrapping.
 
     iWrappingRatio
      Offset ratio for wrapping.
 
     iSimplifAccuracy
      Accuracy for simplification.

   **Returns:** 
      oSweptVolumeDocuments: Documents containing the results.

   **Parameters:**

     iReplay
      Replay on which we perfom the swept volume.
 
     iProductsToSwept
      Selection of products to sweep.
 
     iProductReference
      Product taken as a reference.
 
     iLODMode
      Do we want levels of details or not?
 
     iAccuracy
      Filtering positions parameter.
 
     iPerformWrapping
      Do we perform a wrapping?
 
     iPerformSimplif
      Do we perform a simplification?
 
     iWrappingGrain
      Grain for wrapping.
 
     iWrappingRatio
      Offset ratio for wrapping.
 
     iSimplifAccuracy
      Accuracy for simplification.

   **Returns:** 
      oSweptVolumeDocuments: Documents containing the results.

   **Parameters:**

     iSweptAble
      Track (or any other thing that implements CATISweptAble) on which we perfom the swept volume.
 
     iProductsToSwept
      Selection of products to sweep.
 
     iProductReference
      Product taken as a reference.
 
     iLODMode
      Do we want levels of details or not?
 
     iAccuracy
      Filtering positions parameter.
 
     iPerformWrapping
      Do we perform a wrapping?
 
     iPerformSimplif
      Do we perform a simplification?
 
     iWrappingGrain
      Grain for wrapping.
 
     iWrappingRatio
      Offset ratio for wrapping.
 
     iSimplifAccuracy
      Accuracy for simplification.

   **Returns:** 
      oSweptVolumeDocuments: Documents containing the results.
