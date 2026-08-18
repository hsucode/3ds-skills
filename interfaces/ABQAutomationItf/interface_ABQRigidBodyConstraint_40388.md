# ABQRigidBodyConstraint (Object)

*** Represents an Abaqus rigid body constraint (ABQRigidBodyConstraint) object.***

 ## Property Index

    [**MoveToCenterOfMass**](#MoveToCenterOfMass)
  Sets or returns the move to center of mass flag.

    [**NumPinSupports**](#NumPinSupports)
  Gets the number of pin point supports for the rigid body.

    [**NumTieSupports**](#NumTieSupports)
  Gets the number of tie point supports for the rigid body.

 ## Method Index

    [**AddSupportFromBody**](#AddSupportFromBody)
  Creates a new support for the body and adds it to the description of the
 Analysis Entity.

    [**AddSupportFromPart**](#AddSupportFromPart)
  Creates a new support for the part and adds it to the description of the
 Analysis Entity.

    [**AddSupportFromPublication**](#AddSupportFromPublication)
   Adds a support to the Rigid body constraint.

    [**ClearPinSupports**](#ClearPinSupports)
  Clears the pin point supports for the rigid body.

    [**ClearTieSupports**](#ClearTieSupports)
  Clears the tie point supports for the rigid body.

    [**GetPinSupports**](#GetPinSupports)
  Gets the pin point supports for the rigid body.

    [**GetTieSupports**](#GetTieSupports)
  Gets the tie point supports for the rigid body.

    [**SetHandler**](#SetHandler)
  Set the handler for the rigid body.

    [**SetHandlerFromPublication**](#SetHandlerFromPublication)
  Sets the handler for the Rigid body constraint.

    [**SetPinSupports**](#SetPinSupports)
  Sets the pin point supports for the rigid body.

    [**SetTieSupports**](#SetTieSupports)
  Sets the tie point supports for the rigid body.

 ## Properties

 Sets or returns the move to center of mass flag.

 Gets the number of pin point supports for the rigid body.

 Gets the number of tie point supports for the rigid body.

 ## Methods

 Creates a new support for the body and adds it to the description of the
 Analysis Entity.

   **Parameters:**

     iProduct
        The CATIAProduct specifying the positioning object.

     iBody
                 The CATIABody specifying the object that is being pointed to.

 Refer: CATIABody , CATIAProduct

 Creates a new support for the part and adds it to the description of the
 Analysis Entity.

   **Parameters:**

     iProduct
        The CATIAProduct specifying the positioning object.

     iSupport
                 The CATIAPart specifying the object that is being pointed to.

 Refer: CATIAPart , CATIAProduct

  Adds a support to the Rigid body constraint. If the support already exists, it is removed.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the rigid body constraint is applied.

     iPublication
                 The CATIA Publication specifying the region to which the rigid body constraint is applied.

 Refer: CATIAPublication

 Clears the pin point supports for the rigid body.

 Clears the tie point supports for the rigid body.

 Gets the pin point supports for the rigid body.

   **Parameters:**

     oProducts
      Safe array of products for the support region as CATIReferences.
   This array has a one-to-one mapping with the regions array.

     oRegions
       Safe array of supports as CATIReferences.
   This array has a one-to-one mapping with the products array.

 Gets the tie point supports for the rigid body.

   **Parameters:**

     oProducts
      Safe array of products for the support region as CATIReferences.
   This array has a one-to-one mapping with the regions array.

     oRegions
       Safe array of supports as CATIReferences.
   This array has a one-to-one mapping with the products array.

 Set the handler for the rigid body.

   **Parameters:**

     iProduct
        The CATIAProduct specifying the positioning object.

     iRef
      The CATIAReference specifying the object that is being pointed to.

 Sets the handler for the Rigid body constraint. Any previously set
 handler will be replaced with the new value.

   **Parameters:**

     iProduct
        The CATIA Product for handeler.

     iPublication
                 The CATIA Publication for handeler.

 Refer: CATIAPublication

 Sets the pin point supports for the rigid body.  Any previously set
 pin supports will be replaced with this new list.
 At least one item in the list is required.

   **Parameters:**

     iProducts
      Safe array of products for the support region as CATIReferences.
   This array has a one-to-one mapping with the regions array.

     iRegions
       Safe array of supports as CATIReferences.
   This array has a one-to-one mapping with the products array.

 Sets the tie point supports for the rigid body.  Any previously set
 tie supports will be replaced with this new list.
 At least one item in the list is required.

   **Parameters:**

     iProducts
      Safe array of products for the support region as CATIReferences.
   This array has a one-to-one mapping with the regions array.

     iRegions
       Safe array of supports as CATIReferences.
   This array has a one-to-one mapping with the products array.
