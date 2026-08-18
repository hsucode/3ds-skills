# HybridShapeSymmetry (Object)

*** Represents the hybrid shape symmetry feature object.***  

 **Role**: To access the data of the symmetry shape feature object.
 The data includes:
 
 -  The element to be transformed 
 -  The reference element which can be a point, a line or a plane 
 
 LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 
 
 Use the CATIAHybridShapeFactory to create HybridShapeFeature object.
 
   **See also:** 

---

 ## Property Index
 
    [**CreationMode**](#CreationMode)
   Returns or sets the creation mode(creation or modification).
 
    [**ElemToSymmetry**](#ElemToSymmetry)
  Returns or sets the element to transform.
 
    [**Reference**](#Reference)
  Returns or sets the reference element.
 
    [**VolumeResult**](#VolumeResult)
   Returns or sets the volume result.

 ## Properties   

 **Example**:
 
 This example retrieves in `Elem` the element to transform for the `Symmetry` hybrid shape feature.
