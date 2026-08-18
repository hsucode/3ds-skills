# HybridShapeRotate (Object)

*** Represents the hybrid shape rotate feature object.***  

 **Role**: To access the data of the hybrid shape rotate feature object.
 This data includes:
 
 -  The element to be rotated 
 -  The rotation axis 
 -  The angle and its value 
 
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 

 Use the CATIAHybridShapeFactory to create HybridShapeFeature object.
 
   **See also:** 

---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns the rotation angle.
 
    [**AngleValue**](#AngleValue)
  Returns or sets the rotation angle value.
 
    [**Axis**](#Axis)
  Returns or sets the rotation axis.
 
    [**ElemToRotate**](#ElemToRotate)
  Retuns or sets  the element to be rotated.
 
    [**FirstElement**](#FirstElement)
  Returns or sets the first element defining the rotation angle.
 
    [**FirstPoint**](#FirstPoint)
  Returns or sets the first point defining the rotation.
 
    [**OrientationOfFirstElement**](#OrientationOfFirstElement)
  Returns or sets the orientation of the first element defining the rotation angle.
 
    [**OrientationOfSecondElement**](#OrientationOfSecondElement)
  Returns or sets the orientation of the second element defining the rotation angle.
 
    [**RotationType**](#RotationType)
  Returns or sets the type of the rotation definition.
 
    [**SecondElement**](#SecondElement)
  Returns or sets the second element defining the rotation angle.
 
    [**SecondPoint**](#SecondPoint)
  Returns or sets the second point defining the rotation.
 
    [**ThirdPoint**](#ThirdPoint)
  Returns or sets the third point defining the rotation.
 
    [**VolumeResult**](#VolumeResult)
   Returns or sets the volume result.

 ## Method Index
 
    [**GetCreationMode**](#GetCreationMode)
  Gets the creation mode.
 
    [**SetCreationMode**](#SetCreationMode)
   Sets the creation mode(creation or modification).

 ## Properties   

 **Example**:
 This example retrieves in `AngleValue` the angle value for the `Rotate` hybrid shape feature.


 **Example**:
 This example retrieves in `Elem` the element to be rotated for the `Rotate` hybrid shape feature.


 ## Methods   

 **Example**:
 
 This example retrieves in `oCreation` the creation mode
 for the `hybShpRotate` hybrid shape feature.
