# ABQGravity (Object)

***   Represents an Abaqus gravity (ABQGravity) object.***

 **Role:** Access an Abaqus gravity load object or determine its properties.

 ## Property Index

    [**UselocalCsys**](#UselocalCsys)
  Sets or returns a boolean indicating whether local coordinate system
  is used in Gravity load.

    [**comp1**](#comp1)
 Sets or returns the gravity component in the 1-direction.

    [**comp2**](#comp2)
 Sets or returns the gravity component in the 2-direction.

    [**comp3**](#comp3)
 Sets or returns the gravity component in the 3-direction.

    [**localCsys**](#localCsys)
 Sets or returns the local coordinate system of the gravity load.

 ## Method Index

    [**GetLocalCsysFromPublication**](#GetLocalCsysFromPublication)
  Gets the published local coordinate system of the gravity load.

    [**SetLocalCsysFromPublication**](#SetLocalCsysFromPublication)
  Sets the published local coordinate system of the gravity load.

 ## Properties

 Sets or returns a boolean indicating whether local coordinate system
  is used in Gravity load.

   **Returns:**
    boolean specifying whether local csys is active.

Sets or returns the gravity component in the 1-direction.

   **Returns:**
    The gravity component in the 1-direction.

Sets or returns the gravity component in the 2-direction.

   **Returns:**
    The gravity component in the 2-direction.

Sets or returns the gravity component in the 3-direction.

   **Returns:**
    The gravity component in the 3-direction.

Sets or returns the local coordinate system of the gravity load.

   **Returns:**
    The local coordinate system.

 ## Methods

 Gets the published local coordinate system of the gravity load.

   **Parameters:**

     oProduct
        The CATIA Product specifying the local coordinate system publication.

     oPubAxisSystem
                 The CATIA Axis system.

 Refer: CATIAAxisSystem

 Sets the published local coordinate system of the gravity load.

   **Returns:**
    Fails if the publication is not an axis system.
   **Parameters:**

     iProduct
        The CATIA Product specifying the local coordinate system publication.

     iPublication
                 The CATIA Publication on the axis system.

 Refer: CATIAPublication
