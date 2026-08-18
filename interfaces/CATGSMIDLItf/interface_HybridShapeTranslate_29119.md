# HybridShapeTranslate (Object)

*** Represents the hybrid shape translate feature object.***  

 **Role**: To access the data of the hybrid shape translate feature object.
 This data includes:

-  The element to translate 
-  The translation direction 
-  The translation distance and its value 

 LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 
 
 Use the CATIAHybridShapeFactory to create HybridShapeFeature object.
 
   **See also:** 

---

 ## Property Index
 
    [**CoordXValue**](#CoordXValue)
  Returns or sets the translate X coordinate value.
 
    [**CoordYValue**](#CoordYValue)
  Returns or sets the translate Y coordinate value.
 
    [**CoordZValue**](#CoordZValue)
  Returns or sets the translate Z coordinate value.
 
    [**Direction**](#Direction)
  Returns or sets  the translate direction.
 
    [**Distance**](#Distance)
  Returns the translate distance.
 
    [**DistanceValue**](#DistanceValue)
  Returns or sets the translate distance value.
 
    [**ElemToTranslate**](#ElemToTranslate)
  Returns or sets the element to translate.
 
    [**FirstPoint**](#FirstPoint)
  Returns or sets the first point defining the translation.
 
    [**RefAxisSystem**](#RefAxisSystem)
  Returns or Sets the reference Axis System for Translate feature.
 
    [**SecondPoint**](#SecondPoint)
  Returns or sets the second point defining the translation.
 
    [**VectorType**](#VectorType)
  Returns or sets the way the translation vector is defined.
 
    [**VolumeResult**](#VolumeResult)
   Returns or sets the volume result.

 ## Method Index
 
    [**GetCreationMode**](#GetCreationMode)
  Gets the creation mode.
 
    [**SetCreationMode**](#SetCreationMode)
   Sets the creation mode(creation or modification).

 ## Properties   

 **Example**
 
 This example retrieves in `Dir` the translation direction for the `Translate` hybrid shape feature.


 **Example**
 
 This example retrieves in `DistVal` the translation distance value for the `Translate` hybrid shape feature.


 **Example**
 
 This example retrieves in `Element` the element to be translated for the `Translate` hybrid shape feature.


 ## Methods   

 **Example**:
 
 This example retrieves in `oCreation` the creation mode
 for the `hybShpTranslate` hybrid shape feature.
