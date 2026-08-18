# ABQSmoothCoupling (Object)

*** Represents an Abaqus smooth coupling (ABQSmoothCoupling) object.***

 ## Property Index

    [**NumExclusionRegions**](#NumExclusionRegions)
  Retrieves the number of currently active exclusion regions.

    [**NumSupports**](#NumSupports)
  Retrieves the number of supports.

    [**UR1**](#UR1)
  Returns or sets the UR1 degree of freedom.

    [**UR2**](#UR2)
  Returns or sets the UR2 degree of freedom.

    [**UR3**](#UR3)
  Returns or sets the UR3 degree of freedom.

    [**localCsys**](#localCsys)
  Returns or sets the local coordinate system.

 ## Method Index

    [**AddSupportFromPublication**](#AddSupportFromPublication)
   Adds a support to the coupling.

    [**AddSupportFromReference**](#AddSupportFromReference)
  AddSupportFromReference - adds a support to the coupling.

    [**ClearExclusionRegions**](#ClearExclusionRegions)
  Clears the exclusion regions list.

    [**ClearHandler**](#ClearHandler)
  Clears the handler.

    [**GetExclusionRegions**](#GetExclusionRegions)
  Returns the exclusion regions for the coupling.

    [**GetHandler**](#GetHandler)
  Returns the handler for the coupling.

    [**GetLocalCsysFromPublication**](#GetLocalCsysFromPublication)
  Gets the published local coordinate system of for the coupling.

    [**GetSupports**](#GetSupports)
  Returns the supports for the coupling.

    [**SetExclusionRegions**](#SetExclusionRegions)
  Sets the exclusion regions for the coupling.

    [**SetHandler**](#SetHandler)
  Sets the handler for the coupling.

    [**SetHandlerFromPublication**](#SetHandlerFromPublication)
   Sets the handler for the coupling.

    [**SetLocalCsysFromPublication**](#SetLocalCsysFromPublication)
  Sets the published local coordinate system for the coupling.

    [**SetSupports**](#SetSupports)
  Sets the support regions for the coupling.

 ## Properties

 Retrieves the number of currently active exclusion regions.

 Retrieves the number of supports.

 Returns or sets the UR1 degree of freedom.

 Returns or sets the UR2 degree of freedom.

 Returns or sets the UR3 degree of freedom.

 Returns or sets the local coordinate system.  If nothing is
 passed in then it defaults to the global coordinate system.

 ## Methods

  Adds a support to the coupling.  If the support
  already exists, it is removed from the coupling.  If an attempt
  to remove the last support is made, the support is maintained
  and an error is returned.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the smooth coupling is applied.

     iPublication
                 The CATIA Publication specifying the region to which the smooth coupling is applied.

 Refer: CATIAPublication

 AddSupportFromReference - adds a support to the coupling.  If the support
   already exists, it is removed from the coupling.  If an attempt
   to remove the last support is made, the support is maintained
   and an error is returned.

   **Parameters:**

     iReference
         The reference to the product as a CATIAReference.

     iSupport
        The reference to the support as a CATIAReference.

 Clears the exclusion regions list.

 Clears the handler.

 Returns the exclusion regions for the coupling.
 param oProducts
   Returned safe array of products for the excluded region,
   as CATIAReferences.
   This array has a one-to-one mapping with the regions array.

   **Parameters:**

     oRegions
       Returned safe array of regions to exclude, as CATIAReferences.
   This array has a one-to-one mapping with the products array.

 Returns the handler for the coupling.

   **Parameters:**

     oProduct
      The product for the handler.

     oRef
      The reference to the handler.

 Gets the published local coordinate system of for the coupling.

   **Parameters:**

     oProduct
        The CATIA Product specifying the local coordinate system publication.

     oPubAxisSystem
                 The CATIA Axis system.

 Refer: CATIAAxisSystem

 Returns the supports for the coupling.

   **Parameters:**

     oProducts
      Returned safe array of products for the supports, as CATIAReferences.
   This array has a one-to-one mapping with the supports array.

     oSupports
      Returned safe array of supports, as CATIAReferences.
   This array has a one-to-one mapping with the products array.

 Sets the exclusion regions for the coupling.  Any previously set
 exclusion regions will be replaced with this new list.
 The list of excluded regions can be cleared by passing in two
 empty lists for the products and the regions.  Note: null values
 for products and regions are not accepted.

   **Parameters:**

     iProducts
      Safe array of products for the excluded region, as CATIAReferences.
   This array has a one-to-one mapping with the regions array.

     iRegions
       Safe array of regions to exclude, as CATIAReferences.
   This array has a one-to-one mapping with the products array.

 Sets the handler for the coupling.  Any previously set
 handler will be replaced with this new value.

   **Parameters:**

     iProduct
      The product for the handler.

     iRef
      The reference to the handler.

  Sets the handler for the coupling.  Any previously set
  handler will be replaced with this new value.

   **Parameters:**

     iProduct
        The CATIA Product for handeler.

     iPublication
                 The CATIA Publication for handeler.

 Refer: CATIAPublication

 Sets the published local coordinate system for the coupling.
 Fails if the publication is not an axis system.

   **Parameters:**

     iProduct
        The CATIA Product specifying the local coordinate system publication.

     iPublication
                 The CATIA Publication on the axis system.

 Refer: CATIAPublication

 Sets the support regions for the coupling.  Any previously set
 support regions will be replaced with this new list.
 At least one item in the list is required.

   **Parameters:**

     iProducts
      Safe array of products for the support region as CATIAReferences.
   This array has a one-to-one mapping with the regions array.

     iRegions
       Safe array of supports as CATIAReferences.
   This array has a one-to-one mapping with the products array.
