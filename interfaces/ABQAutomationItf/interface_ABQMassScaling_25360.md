# ABQMassScaling (Object)

*** Represents an Abaqus Mass Scaling entity.***

 **Role**: Used to access the properties of a Mass Scaling
 entity.

 ## Property Index

    [**FrequencyIncrement**](#FrequencyIncrement)
  Sets or returns the scaling frequency increment.

    [**FrequencyInterval**](#FrequencyInterval)
  Sets or returns the scaling frequency interval.

    [**FrequencyType**](#FrequencyType)
  Sets or returns the scaling frequency type.

    [**Global**](#Global)
  Sets or returns whether the mass scaling is global.

    [**NumSupports**](#NumSupports)
  Retrieves the number of supports.

    [**ScaleFactor**](#ScaleFactor)
  Sets or returns the scale factor.

    [**ScaleFactorOn**](#ScaleFactorOn)
  Sets or returns whether the scale factor is active.

    [**TargetMethod**](#TargetMethod)
  Sets or returns the target time scaling method.

    [**TargetTime**](#TargetTime)
  Sets or returns the scaling target time.

    [**TargetTimeOn**](#TargetTimeOn)
  Sets or returns whether the target time scaling is active.

    [**Variable**](#Variable)
  Sets or returns whether the mass scaling is variable.

 ## Method Index

    [**AddSupportForBody**](#AddSupportForBody)
  Adds the specified body as a support.

    [**AddSupportFromProduct**](#AddSupportFromProduct)
  Adds the specified product reference as a support.

    [**AddSupportFromPublication**](#AddSupportFromPublication)
  Adds a support from the publication.

    [**ClearSupports**](#ClearSupports)
  Clear the list of supports.

    [**GetSupports**](#GetSupports)
  Gets the supports that define the mass scaling region(s).

    [**SetSupports**](#SetSupports)
  Sets the supports that define the mass scaling region(s).

 ## Properties

 Sets or returns the scaling frequency increment.
 Applies only when FrequencyType is ABQ_INCREMENT.

 Sets or returns the scaling frequency interval.
 Applies only when FrequencyType is ABQ_INTERVAL.

 Sets or returns the scaling frequency type.

 Sets or returns whether the mass scaling is global.

 Retrieves the number of supports.

 Sets or returns the scale factor.

 Sets or returns whether the scale factor is active.

 Sets or returns the target time scaling method.
 Applies only when target time is active.

 Sets or returns the scaling target time.

 Sets or returns whether the target time scaling is active.

 Sets or returns whether the mass scaling is variable.

 ## Methods

 Adds the specified body as a support.

   **Parameters:**

     iProduct
        The CATIAProduct specifying the positioning object.

     iBody
                 The CATIABody to serve as the support.

 Refer: CATIABody , CATIAProduct

 Adds the specified product reference as a support.
 If the support already exists then it is removed.

   **Parameters:**

     iProduct
        The CATIAProduct specifying the positioning object.

     iSupport
        The CATIAReference to serve as the support.

 Adds a support from the publication. If the support already exists, it is removed.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the mass scaling is applied.

     iPublication
                 The CATIA Publication specifying the region to which the mass scaling is applied.

 Refer: CATIAPublication

 Clear the list of supports.

 Gets the supports that define the mass scaling region(s).

   **Parameters:**

     oProducts
      Returned safe array of products for the supports,
   as CATIAReferences.
   This array has a one-to-one mapping with the supports array.

     oSupports
      Returned safe array of supports, as CATIAReferences.
   This array has a one-to-one mapping with the products array.

 Sets the supports that define the mass scaling region(s).
 Any previously set
 support regions will be replaced with this new list.
 The list must contain at least one item.

   **Parameters:**

     iProducts
      Safe array of products for the supports as CATIAReferences.
   This array has a one-to-one mapping with the supports array.

     iSupports
       Safe array of supports as CATIAReferences.
   This array has a one-to-one mapping with the products array.
