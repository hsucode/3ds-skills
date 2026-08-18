# HybridShapeDevelop (Object)

*** Represents the hybrid shape develop feature object.***  

 **Role**: To access the data of the hybrid shape develop feature object.
 This data includes:
 
 - The developing mode
 - The positining mode used for the 2D wire
 - The 2D wire to be developed
 - The positioning transformation
 - The support revolution surface on which the development is operated
 - The point designated as the origin of the planar 2D wire
 The direction corresponding to the first axis of the
 planar axis system related to the planar 2D wire
 - The development origin on the support surface
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeDevelop object.
 
   **See also:** 

---

 ## Property Index
 
    [**Mode**](#Mode)
  Returns or sets the developing mode.
 
    [**ModePos**](#ModePos)
  Returns or sets the positioning mode used for the 2D wire.
 
    [**PlaneAxisDirection**](#PlaneAxisDirection)
  Returns or sets the direction corresponding to the first axis of the
 planar axis system related to the planar 2D wire.
 
    [**PlaneAxisOrigin**](#PlaneAxisOrigin)
  Returns or sets the point designated as the origin of the planar 2D wire.
 
    [**PointOnSupport**](#PointOnSupport)
  Returns or sets the development origin on the support surface.
 
    [**PositionedWire**](#PositionedWire)
  Returns or sets the positioning transformation.
 
    [**Support**](#Support)
  Returns or sets the support revolution surface on which the development
 is operated.
 
    [**WireToDevelop**](#WireToDevelop)
  Returns or sets the 2D wire to be developed.

 ## Method Index
 
    [**GetPlaneAxisAngle**](#GetPlaneAxisAngle)
  Retrieves the rotation angle.
 
    [**GetPlaneAxisCoord**](#GetPlaneAxisCoord)
  Retrieves the translation coordinates.
 
    [**GetPlaneAxisSwapAxes**](#GetPlaneAxisSwapAxes)
  Retrieves the inversion axes from their previous definitions.
 
    [**SetPlaneAxisAngle**](#SetPlaneAxisAngle)
  Sets the rotation angle.
 
    [**SetPlaneAxisCoord**](#SetPlaneAxisCoord)
  Sets the translation coordinates.
 
    [**SetPlaneAxisSwapAxes**](#SetPlaneAxisSwapAxes)
  Sets the inversion axes from their previous definitions.

 ## Properties   

 ## Methods   

   **Returns:** 
       The rotation value

   **Parameters:**

     iCoorIdx
       The coordinate index
     
Legal values: 1 for X and 2 for Y

   **Returns:** 
       The coordinate value

   **Parameters:**

     iI
       == NOT USED YET == 
   Must always be set to 0 

   **Returns:** 
       The inversion value
   **Legal values**: 
   
     CATGSMAxisInversionMode_None
     No axis inverted
     CATGSMAxisInversionMode_X
     Only the X axis is inverted
     CATGSMAxisInversionMode_Y
     Only the Y axis is inverted
     CATGSMAxisInversionMode_Both
     Both axes are inverted

   **Parameters:**

     iAngle
       The rotation angle value.

   **Parameters:**

     iCoorIdx
       The coordinate index
     
Legal values: 1 for X and 2 for Y
 
     iCoordValue
      The coordinate value

   **Parameters:**

     iIdx
       == NOT USED YET == 
   Must always be set to 0
 
     iInversionValue
       The inversion value
   **Legal values**: 
   
     CATGSMAxisInversionMode_None
     No axis inverted
     CATGSMAxisInversionMode_X
     Only the X axis is inverted
     CATGSMAxisInversionMode_Y
     Only the Y axis is inverted
     CATGSMAxisInversionMode_Both
     Both axes are inverted

---
