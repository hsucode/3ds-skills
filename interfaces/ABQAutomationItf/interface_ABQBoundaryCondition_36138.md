# ABQBoundaryCondition (Object)

*** Represents the base interface for Abaqus boundary condition objects.***

 **Role:** The ABQBoundaryCondition interface manages the common properties of any boundary condition.

 ## Property Index

    [**ActivationStatus**](#ActivationStatus)
  Sets or Returns a boolean indicating whether the boundary
 condition is activated.

    [**ApplyUserSubroutine**](#ApplyUserSubroutine)
  Sets or returns the user subroutine flag.

    [**Regions**](#Regions)
  Returns the region to which the boundary condition is applied.

    [**SmoothAmplitude**](#SmoothAmplitude)
  Sets or returns the Smooth Amplitude, given the reference of the Smooth amplitude.

    [**Status**](#Status)
  Returns the propagating status of the boundary condition.

    [**TabularAmplitude**](#TabularAmplitude)
  Sets or returns the amplitude, given the Tabular amplitude reference.

    [**Type**](#Type)
  Returns the type of the boundary condition.

 ## Method Index

    [**AddSupportFromProduct**](#AddSupportFromProduct)
  Creates a new support and adds it to the description of the Analysis Entity.

    [**AddSupportFromPublication**](#AddSupportFromPublication)
  Creates a new support and adds it to the description of the Analysis Entity.

    [**AddSupportFromReference**](#AddSupportFromReference)
  Creates a new support and adds it to the description of the Analysis Entity.

 ## Properties

 Sets or Returns a boolean indicating whether the boundary
 condition is activated.

   **Returns:**
    The activation status.

 Sets or returns the user subroutine flag.

   **Returns:**
     A boolean specifying whether a user subroutine will be applied.

 Returns the region to which the boundary condition is applied.

   **Returns:**
    The region

 Sets or returns the Smooth Amplitude, given the reference of the Smooth amplitude.

   **Returns:**
    The amplitude object.

 Returns the propagating status of the boundary condition.

   **Returns:**
    The propagating status for example: if the boundary condition feature is created,
 it will return "CREATED"
 if the boundary condition feature is propagated from previous step,
 it will return "PROPAGATED"

 Sets or returns the amplitude, given the Tabular amplitude reference.

   **Returns:**
    The amplitude object.

 Returns the type of the boundary condition.

   **Returns:**
    The type of the boundary condition

 ## Methods

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the boundary condition is applied.

     iSupport
        The CATIA Reference specifying the region to which the boundary condition is applied.

 Refer: CATIAReference, CATIAProduct

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the boundary condition is applied.

     iPublication
                 The CATIA Publication specifying the region to which the boundary condition is applied.

 Refer: CATIAPublication

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iReference
        The CATIA Reference specifying the object to which the boundary condition is applied.

     iSupport
        The CATIA Reference specifying the region to which the boundary condition is applied.

 Refer: CATIAReference
