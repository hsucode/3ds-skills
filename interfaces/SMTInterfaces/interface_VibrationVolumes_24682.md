# VibrationVolumes (Object)

***   Interface to compute vibration volumes***  

---

 ## Method Index
 
    [**CleanUp**](#CleanUp)
  Cleans up.
 
    [**ComputeVibrationVolume**](#ComputeVibrationVolume)
  Computes a vibration volume, from a position input file.
 
    [**ComputeVibrationVolumeFromTrack**](#ComputeVibrationVolumeFromTrack)
  Computes a vibration volume, from a track.
 
    [**ComputeVibrationVolumeFromTrackWithAReference**](#ComputeVibrationVolumeFromTrackWithAReference)
  Computes a vibration volume, from a track, according to a reference product.
 
    [**ComputeVibrationVolumeWithAReference**](#ComputeVibrationVolumeWithAReference)
  Computes a vibration volume, from a position input file, according to a reference product.
 
    [**VibrationVolumeShapeName**](#VibrationVolumeShapeName)
  Returns the name of the associated shape.

 ## Methods   

   **Parameters:**

     GroupOfSelectedProducts
      Selection of products to make vibrate.
 
     PositionsFilePath
      Positions file path.
 
     iAccuracy
      Grain for wrapping.
 
     iSimplifAccuracy
      Accuracy for simplification. A non positive value makes the simplification inactive.

   **Returns:** 
      VibrationVolumeDocument: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      Selection of products to make vibrate.
 
     iSweptAble
      Track containing the positions.
 
     iAccuracy
      Grain for wrapping.
 
     iSimplifAccuracy
      Accuracy for simplification. A non positive value makes the simplification inactive.

   **Returns:** 
      VibrationVolumeDocument: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      Selection of products to make vibrate.
 
     iReferenceProduct
      Product taken as a reference.
 
     iSweptAble
      Track containing the positions.
 
     iAccuracy
      Grain for wrapping.
 
     iSimplifAccuracy
      Accuracy for simplification. A non positive value makes the simplification inactive.

   **Returns:** 
      VibrationVolumeDocument: Document containing the result.

   **Parameters:**

     iGroupOfSelectedProducts
      Selection of products to make vibrate.
 
     iReferenceProduct
      Product taken as a reference.
 
     PositionsFilePath
      Positions file path.
 
     iAccuracy
      Grain for wrapping.
 
     iSimplifAccuracy
      Accuracy for simplification. A non positive value makes the simplification inactive.

   **Returns:** 
      VibrationVolumeDocument: Document containing the result.
