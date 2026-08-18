# ABQConcentratedForce (Object)

***   Represents an Abaqus concentrated force object (ABQConcentratedForce).***

 **Role:** Access an Abaqus concentrated force object or determine its properties.

 ## Property Index

    [**ApplyUserSubroutine**](#ApplyUserSubroutine)
  Sets or returns the user subroutine flag.

    [**FollowNodalRotation**](#FollowNodalRotation)
  Sets or returns the follow nodal rotation flag.

    [**LoadType**](#LoadType)
 Sets or returns the load type whether Point Load, Distributed Load or Load Density.

    [**UselocalCsys**](#UselocalCsys)
  Sets or returns a boolean indicating whether local coordinate system
  is used in Conc force

    [**cf1**](#cf1)
 Sets or returns the concentrated force component in the 1-direction.

    [**cf2**](#cf2)
 Sets or returns the concentrated force component in the 2-direction.

    [**cf3**](#cf3)
 Sets or returns the concentrated force component in the 3-direction.

    [**cm1**](#cm1)
 Sets or returns the concentrated moment component in the 1-direction.

    [**cm2**](#cm2)
 Sets or returns the concentrated moment component in the 2-direction.

    [**cm3**](#cm3)
 Sets or returns the concentrated moment component in the 3-direction.

    [**localCsys**](#localCsys)
 Sets or returns the local coordinate system of the concentrated force.

 ## Method Index

    [**GetHandler**](#GetHandler)
  Returns the handler for the distributed load.

    [**GetLocalCsysFromPublication**](#GetLocalCsysFromPublication)
  Gets the published local coordinate system of the concentrated force.

    [**GetUseCoordinateSystemType**](#GetUseCoordinateSystemType)
   Get the user coordinate system type.

    [**SetHandler**](#SetHandler)
  Sets the handler for the distributed load.

    [**SetLocalCsysFromPublication**](#SetLocalCsysFromPublication)
  Sets the published local coordinate system of the concentrated force.

    [**SetUseCoordinateSystemType**](#SetUseCoordinateSystemType)
  set the user coordinate system type.

 ## Properties

 Sets or returns the user subroutine flag.

   **Returns:**
     A boolean specifying whether a user subroutine will be applied.

 Sets or returns the follow nodal rotation flag.

Sets or returns the load type whether Point Load, Distributed Load or Load Density.

   **Returns:**
    The load type. **
Legal values**:

 POINTLOAD
 DISTRIBUTEDLOAD
 LOADDENSITY


Sets or returns the concentrated force component in the 2-direction.

   **Returns:**
    The concentrated force component in the 2-direction.

Sets or returns the concentrated force component in the 3-direction.

   **Returns:**
    The concentrated force component in the 3-direction.

Sets or returns the concentrated moment component in the 1-direction.

   **Returns:**
    The concentrated moment component in the 1-direction.

Sets or returns the concentrated moment component in the 2-direction.

   **Returns:**
    The concentrated moment component in the 2-direction.

Sets or returns the concentrated moment component in the 3-direction.

   **Returns:**
    The concentrated moment component in the 3-direction.

Sets or returns the local coordinate system of the concentrated force.

   **Returns:**
    The local coordinate system.

 ## Methods

 Returns the handler for the distributed load.

   **Parameters:**

     oProduct
      The product for the handler.

     oRef
      The reference to the handler.

 Gets the published local coordinate system of the concentrated force.

   **Parameters:**

     oProduct
        The CATIA Product specifying the local coordinate system publication.

     oPubAxisSystem
                 The CATIA Axis system.

 Refer: CATIAAxisSystem

  Get the user coordinate system type.

   **Parameters:**

     oCsystemType
    e.g.  ABQ_CARTESIAN,						    ABQ_CYLINDRICAL,
							ABQ_SPHERICAL,
							ABQ_DEFAULTAXIS

 Sets the handler for the distributed load.  Any previously set
 handler will be replaced with this new value.

   **Parameters:**

     iProduct
      The product for the handler.

     iRef
      The reference to the handler.

 Sets the published local coordinate system of the concentrated force.

   **Returns:**
    Fails if the publication is not an axis system.
   **Parameters:**

     iProduct
        The CATIA Product specifying the local coordinate system publication.

     iPublication
                 The CATIA Publication on the axis system.

 Refer: CATIAPublication

 set the user coordinate system type.

   **Parameters:**

     iCsystemType
    e.g.  ABQ_CARTESIAN,						    ABQ_CYLINDRICAL,
							ABQ_SPHERICAL,
							ABQ_DEFAULTAXIS
