# HybridShapeCylinder (Object)

*** Represents the hybrid shape Cylinder feature object.***  

 **Role**: To access the data of the hybrid shape Cylinder feature object.
 This data includes:
 
 - The center of the Cylinder 
 - The Radius of the Cylinder 
 - Length of Cylinder in the given extrusion direction 
 - Length of Cylinder opposite to extrusion direction
 - Direction of extrusion for cylinder. 
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeCylinder object.
 
   **See also:** 

---

 ## Property Index
 
    [**Center**](#Center)
  Returns or sets the center of the cylinder object.
 
    [**Direction**](#Direction)
  Returns or sets the direction of the cylinder object.
 
    [**Length1**](#Length1)
  Returns or sets the length of the cylinder object in the given extrusion direction.
 
    [**Length2**](#Length2)
  Returns or sets the length of the cylinder object in the opposite direction of given extrusion direction.
 
    [**Orientation**](#Orientation)
  Returns or sets the the inversion of extrusion direction.
 
    [**Radius**](#Radius)
  Returns or sets the radius of the cylinder object.
 
    [**SymmetricalExtension**](#SymmetricalExtension)
  Gets or Sets the symmetrical extension of Cylinder (Length 2 = -Length 1).

 ## Method Index
 
    [**InvertOrientation**](#InvertOrientation)
  Inverts the Orientation of Cylinder object.

 ## Properties   

 **Example**:
 
 This example retrieves in `CylinderCenter` the center of the Cylinder,
 for the `Cylinder` hybrid shape feature.


 **Example**:
 
 This example retrieves in `CylinderDirection` the direction of extrusion of the Cylinder,
 for the `Cylinder` hybrid shape feature.


 **Example**:
 
 This example retrieves in `CylinderLength1` the length of the Cylinder in the given
 extrusion direction, for the `Cylinder` hybrid shape feature.


 **Example**:
 
 This example retrieves in `CylinderLength2` the length of the Cylinder in the opposite direction 
 of the given extrusion direction, for the `Cylinder` hybrid shape feature.


 **Example**:
 
 This example retrieves in `IsInverted` the inversion status of extrusion direction 
 for the `Cylinder` hybrid shape feature.


 **Example**:
 
 This example retrieves in `CylinderRadius` the radius of the Cylinder,
 for the `Cylinder` hybrid shape feature.


   **Parameters:**

     iSym
          Symetry flag

 ## Methods   

 **Example**:
 
 This example inverts the orientation for the `Cylinder` hybrid shape feature.


---
