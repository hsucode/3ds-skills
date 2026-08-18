# HybridShapePositionTransfo (Object)

*** Represents the hybrid shape position transformation feature object.***  

 **Role**: To access the data of the hybrid shape position transformation feature object.
 This data includes:
 
 - The positioning mode
 - The profile to be positioned
 - The initila and target planes
 
 Use the  CATIAHybridShapeFactory to create a HybridShapePositionTransfo object.
 
   **See also:** 

---

 ## Property Index
 
    [**InitialDirectionComputationMode**](#InitialDirectionComputationMode)
  Gets or sets the computation mode of the X axis (or direction) of the initial axis system.
 
    [**Mode**](#Mode)
  Returns or sets the positioning mode.
 
    [**Profile**](#Profile)
  Returns or sets the profile to be positioned.

 ## Method Index
 
    [**GetNbPosAngle**](#GetNbPosAngle)
  Gets the number of numerical positioning parameters : first axis direction angles.
 
    [**GetNbPosCoord**](#GetNbPosCoord)
  Gets the number of numerical positioning parameters : origin planar coordinates.
 
    [**GetPosAngle**](#GetPosAngle)
  Returns angles of both initial and target coordinate systems from default positions.
 
    [**GetPosCoord**](#GetPosCoord)
  Returns translation coordinates if both initial and target
  coordinate systems from default positions.
 
    [**GetPosPoint**](#GetPosPoint)
  Returns the points designated as the origins of the initial and target planes.
 
    [**GetPosSwapAxes**](#GetPosSwapAxes)
  Returns axis inversion from previous definitions for both initial and target planes.
 
    [**GetPositionDirection**](#GetPositionDirection)
  Returns the positioning directions.
 
    [**RemoveAllPosAngle**](#RemoveAllPosAngle)
  Removes all numerical positioning parameters : first axis direction angles.
 
    [**RemoveAllPosCoord**](#RemoveAllPosCoord)
  Removes all numerical positioning parameters : origin planar coordinates.
 
    [**SetPosAngle**](#SetPosAngle)
  Sets angles of both initial and target coordinate systems.
 
    [**SetPosCoord**](#SetPosCoord)
  Sets translation coordinates of both initial and target coordinate systems.
 
    [**SetPosPoint**](#SetPosPoint)
  Sets the points designated as the origins of the initial and target planes.
 
    [**SetPosSwapAxes**](#SetPosSwapAxes)
  Sets axis inversion from previous definitions for both initial and target planes.
 
    [**SetPositionDirection**](#SetPositionDirection)
  Sets the positioning directions.

 ## Properties   

   **Parameters:**

     oDirCompMode
         computation mode  = 0 : no X axis specified
                        = 1 : the X axis is implicitly the tangent of the profile 
                              at the origin(the origin then HAS to be on the profile).
                        = 2 : the X axis is specified by a direction by
                              SetPositionDirection(1,UserInputDirection).

 ## Methods   

   **Parameters:**

     oI
        Number of parameters

   **Parameters:**

     oI
         Number of parameters

   **Parameters:**

     iI
       The index of numerical positioning angles in initial
           (value 1) or target (value 2) axis system.
 
     oAngle
       The angle value.

   **Parameters:**

     iI
       The iIndex of numerical positioning coordinates in initial
           (value 1 or 2) or target (value 3 or 4) coordinate system.
 
     oCoordinate
       The coordinate value

   **Parameters:**

     iI
       The plane index: 1 for initial one, 2 for target one
 
     oElem
       The origin point

   **Parameters:**

     iI
       The coordinate system index: 1 for initial one, 2 for target one
 
     oInversion
       The inversion value:
   
    CATGSMAxisInversionMode_None
    No axis inverted
    CATGSMAxisInversionMode_X
    Only the X axis iq inverted
    CATGSMAxisInversionMode_Y
    Only the Y axis is inverted
    CATGSMAxisInversionMode_Both
    Both axes inverted

   **Parameters:**

     iI
       The plane index: 1 for initial one, 2 for target one
 
     oElem
       The direction element

   **Parameters:**

     iI
       The index of numerical positioning angles in initial
           (value 1) or target (value 2) axis system.
 
     iAngle
       The angle value.

   **Parameters:**

     iI
       The iIndex of numerical positioning coordinates in initial
           (value 1 or 2) or target (value 3 or 4) coordinate system.
 
     iCoordinate
       The coordinate value

   **Parameters:**

     iI
       The plane index: 1 for initial one, 2 for target one
 
     iElem
       The origin point

   **Parameters:**

     iI
       The coordinate system index: 1 for initial one, 2 for target one
 
     iInversion
       The inversion value:
   
    CATGSMAxisInversionMode_None
    No axis inverted
    CATGSMAxisInversionMode_X
    Only the X axis iq inverted
    CATGSMAxisInversionMode_Y
    Only the Y axis is inverted
    CATGSMAxisInversionMode_Both
    Both axes inverted

   **Parameters:**

     iI
       The plane index: 1 for initial one, 2 for target one
 
     iElem
       The direction element

---
