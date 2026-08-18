# ABQTemperature (Object)

***   Represents an Abaqus temperature object (ABQTemperature).***

 **Role:** Access an Abaqus temperature object or determine its properties. It has common properties of
  ,

 ## Property Index

    [**ApplyUserSubroutine**](#ApplyUserSubroutine)
  Sets or returns the user subroutine flag.

    [**Distribution**](#Distribution)
  Sets or returns the distribution type associated with this temperature field.

    [**Job**](#Job)
  Sets or returns the Abaqus job associated with this temperature field.

    [**Magnitude**](#Magnitude)
 Sets or returns the magnitude of the temperature field.

    [**Type**](#Type)
  Returns the type of the Temperature.

 ## Method Index

    [**AddSupportFromProduct**](#AddSupportFromProduct)
  This adds the support from a product to the Field.

    [**AddSupportFromPublication**](#AddSupportFromPublication)
  Creates a new support and adds it to the description of the Analysis Entity.

 ## Properties

 Sets or returns the user subroutine flag.

   **Returns:**
     A boolean specifying whether a user subroutine will be applied.

 Sets or returns the distribution type associated with this temperature field.
 This example sets the distribution type to USERDEFINED.

 Sets or returns the Abaqus job associated with this temperature field.       * The job being attached to the temperature field must belong to a thermal case
 and must not belong to same analysis case to which the temperature field belongs.
 This example retrieves the ABQJob abqJob.

Sets or returns the magnitude of the temperature field.

   **Returns:**
    The magnitude of the temperature field.

 Returns the type of the Temperature.

   **Returns:**
    The type of the Temperature.

 ## Methods

 This adds the support from a product to the Field.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the field is applied.

     iSupport
                 The CATIA Reference specifying the region to which the field is applied.

 Refer: CATIAReference , CATIAProduct

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the field is applied.

     iPublication
                 The CATIA Publication specifying the region to which the field is applied.

 Refer: CATIAPublication
