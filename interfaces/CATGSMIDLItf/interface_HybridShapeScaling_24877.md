# HybridShapeScaling (Object)

*** Represents the hybrid shape scaling feature object.***  

 **Role**: To access the data of the hybrid shape feature object.
 This data includes: 

 -  The element to be transformed using the scaling
 -  The reference element for the scaling which is a point or a plane
 -  The ratio and its value 
 
 Use the CATIAHybridShapeFactory to create HybridShapeFeature object.
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 

   **See also:** 

---

 ## Property Index
 
    [**Center**](#Center)
  Returns or sets the reference element.
 
    [**CreationMode**](#CreationMode)
   Returns or sets the creation mode(creation or modification).
 
    [**ElemToScale**](#ElemToScale)
  Returns or sets the element to scale.
 
    [**Ratio**](#Ratio)
  Returns the scaling ratio.
 
    [**RatioValue**](#RatioValue)
  Returns or sets the scaling ratio value.
 
    [**VolumeResult**](#VolumeResult)
   Returns or sets the volume result.

 ## Properties   

 **Example**:
 
 This example retrieves in `Elem` the element to scale for the `Scaling` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Value` the ratio value for the `Scaling` hybrid shape feature.
