# HybridShapeAxisToAxis (Object)

*** Represents the hybrid shape axis to axis tranformation feature object.***  

 **Role**: To access the data of the axis to axis tranformation shape feature object.
 The data includes:
 
 -  The element to be transformed 
 -  The reference axis system 
 -  The target axis system 
 
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 

 Use the CATIAHybridShapeFactory to create HybridShapeFeature object.
 
   **See also:** 

---

 ## Property Index
 
    [**CreationMode**](#CreationMode)
   Returns or sets the creation mode(creation or modification).
 
    [**ElemToTransform**](#ElemToTransform)
  Returns or sets the element to transform.
 
    [**ReferenceAxis**](#ReferenceAxis)
  Returns or sets the reference axis.
 
    [**TargetAxis**](#TargetAxis)
  Returns or sets the target axis.
 
    [**VolumeResult**](#VolumeResult)
   Returns or sets the volume result.

 ## Properties   

 **Example**:
 
 This example retrieves in `Elem` the element to transform for the `AxisToAxis` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Ref` the reference axis for the `AxisToAxis` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Ref` the target axis for the `AxisToAxis` hybrid shape feature.
