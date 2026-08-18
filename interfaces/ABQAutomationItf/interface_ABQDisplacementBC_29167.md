# ABQDisplacementBC (Object)

***   Represents an Abaqus displacement boundary condition (ABQDisplacementBC) object.***

 **Role:** Access an Abaqus displacement boundary condition object or determine its properties.

 ## Property Index

    [**UselocalCsys**](#UselocalCsys)
  Sets or returns a boolean indicating whether local coordinate system
  is used in Displacement BC

    [**localCsys**](#localCsys)
 Sets or returns the local coordinate system of the boundary condition's degrees of freedom.

    [**u1**](#u1)
 Sets or returns the first translational component.

    [**u2**](#u2)
 Sets or returns the second translational component.

    [**u3**](#u3)
 Sets or returns the third translational component.

    [**ur1**](#ur1)
 Sets or returns the first rotational component.

    [**ur2**](#ur2)
 Sets or returns the second rotational component.

    [**ur3**](#ur3)
 Sets or returns the third rotational component.

 ## Method Index

    [**GetDOFActivation**](#GetDOFActivation)
  Gets the activation of a DOF for Displacement BC

    [**GetLocalCsysFromPublication**](#GetLocalCsysFromPublication)
  Gets the published local coordinate system of the Displacement BC.

    [**GetUseCoordinateSystemType**](#GetUseCoordinateSystemType)
   Get the user coordinate system type.

    [**SetDOFActivation**](#SetDOFActivation)
  Sets the activation of a DOF for Displacement BC

    [**SetLocalCsysFromPublication**](#SetLocalCsysFromPublication)
  Sets the published local coordinate system of the Displacement BC.

    [**SetUseCoordinateSystemType**](#SetUseCoordinateSystemType)
  Set the user coordinate system type.

 ## Properties

 Sets or returns a boolean indicating whether local coordinate system
  is used in Displacement BC

   **Returns:**
    boolean specifying whether local csys is active.

Sets or returns the local coordinate system of the boundary condition's degrees of freedom.

   **Returns:**
    The local coordinate system.

Sets or returns the first translational component.

   **Returns:**
    The  first translational component.

Sets or returns the second translational component.

   **Returns:**
    The second translational component.

Sets or returns the third translational component.

   **Returns:**
    The third translational component.

Sets or returns the first rotational component.

   **Returns:**
    The second rotational component.

Sets or returns the second rotational component.

   **Returns:**
    The second rotational component.

Sets or returns the third rotational component.

   **Returns:**
    The  third rotational component.

 ## Methods

 Gets the activation of a DOF for Displacement BC

   **Parameters:**

     iDOF
        The DOF number from 1 to 6, in order U1 = 1,...., UR3 = 6.

     oFlag
                 DOF activation status true or false.

 Gets the published local coordinate system of the Displacement BC.

   **Parameters:**

     oProduct
        The CATIA Product specifying the local coordinate system publication.

     oPubAxisSystem
                 The CATIA Axis system.

 Refer: CATIAAxisSystem

  Get the user coordinate system type.

   **Parameters:**

     oCsystemType
    e.g. ABQ_CARTESIAN (for Cartesian coordinate system),						   ABQ_CYLINDRICAL (for Cylindrical coordinate system),
						   ABQ_SPHERICAL (for Spherical coordinate system),

 Sets the activation of a DOF for Displacement BC

   **Parameters:**

     iDOF
        The DOF number from 1 to 6, in order U1 = 1,...., UR3 = 6.

     iFlag
                 DOF activation status true or false.

 Sets the published local coordinate system of the Displacement BC.

   **Returns:**
    Fails if the publication is not on the axis system.
   **Parameters:**

     iProduct
        The CATIA Product specifying the local coordinate system publication.

     iPublication
                 The CATIA Publication on the axis system.

 Refer: CATIAPublication

 Set the user coordinate system type.

   **Parameters:**

     iCsystemType
    e.g. ABQ_CARTESIAN (for Cartesian coordinate system),						   ABQ_CYLINDRICAL (for Cylindrical coordinate system),
						   ABQ_SPHERICAL (for Spherical coordinate system),
