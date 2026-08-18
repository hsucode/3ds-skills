# HybridShapeAffinity (Object)

*** Represents the hybrid shape affinity feature object.***  

 **Role**: To access the data of the hybrid shape affinity feature object.
 This data includes:
 
 - The element to transform using the affinity 
 - The affinity reference coordinate system origin 
 - The affinity reference coordinate system reference plane 
 - The affinity reference coordinate system first direction 
 - The affinity ratio along the x, y and z directions of the reference coordinate system 
 - The element to transform using the affinity 
 
 The reference coordinate system is always a direct one.
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 

 Use the  CATIAHybridShapeFactory to create a HybridShapeAffinity object.
 
   **See also:** 

---

 ## Property Index
 
    [**AxisFirstDirection**](#AxisFirstDirection)
  Returns or sets the first direction of the reference coordinate system.
 
    [**AxisOrigin**](#AxisOrigin)
  Returns or sets the origin of the reference coordinate system.
 
    [**AxisPlane**](#AxisPlane)
  Returns or sets the reference plane of the reference coordinate system.
 
    [**CreationMode**](#CreationMode)
   Returns or sets the creation mode(creation or modification).
 
    [**ElemToTransform**](#ElemToTransform)
  Returns or sets the element to transform using the affinity.
 
    [**VolumeResult**](#VolumeResult)
   Returns or sets the volume result.
 
    [**XRatios**](#XRatios)
  Returns the affinity ratio along the X Direction of the reference coordinate system.
 
    [**YRatios**](#YRatios)
  Returns the affinity ratio along the Y Direction of the reference coordinate system.
 
    [**ZRatios**](#ZRatios)
  Returns the affinity ratio along the Z Direction of the reference coordinate system.

 ## Properties   

 **Example**:
 
 This example retrieves in `ElementToTransform` the element to transform
 for the `Affinity` hybrid shape feature.


 **Example**:
 
 This example retrieves in `X` the ratio of the affinity along the X Direction
 of the reference coordinate system
 used by the `Affinity` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Y` the ratio of the affinity along the Y Direction
 of the reference coordinate system
 used by the `Affinity` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Z` the ratio of the affinity along the Z Direction
 of the reference coordinate system
 used by the `Affinity` hybrid shape feature.


---
