# ABQLoad (Object)

***   Represents the base interface for all load objects.***

 **Role:** The ABQLoad interface manages the common properties
 of any load.

 ## Property Index

    [**ActivationStatus**](#ActivationStatus)
  Sets or returns the activation status.

    [**Amplitude**](#Amplitude)
  Sets or returns the amplitude, given the name of the amplitude.

    [**Regions**](#Regions)
  Returns the region to which the load is applied.

    [**SmoothAmplitude**](#SmoothAmplitude)
  Sets or returns the Smooth Amplitude, given the refernce of the Smooth amplitude.

    [**Status**](#Status)
  Returns the propagating status of the load.

    [**TabularAmplitude**](#TabularAmplitude)
  Sets or returns the amplitude, given the Tabular amplitude refrence.

    [**Type**](#Type)
  Returns the type of the load.

    [**UseAmplitude**](#UseAmplitude)
  Sets or returns a boolean indicating whether amplitude
  is used in a load

 ## Method Index

    [**AddSupportFromProduct**](#AddSupportFromProduct)
  Creates a new support and adds it to the description of the Analysis Entity.

    [**AddSupportFromPublication**](#AddSupportFromPublication)
  Creates a new support and adds it to the description of the Analysis Entity.

    [**AddSupportFromReference**](#AddSupportFromReference)
  Creates a new support and adds it to the description of the Analysis Entity.

 ## Properties

 Sets or returns the activation status.

   **Returns:**
    A boolean specifying whether the pressure is activated.

 Sets or returns the amplitude, given the name of the amplitude.

   **Returns:**
    The amplitude object selected.

 Returns the region to which the load is applied.

   **Returns:**
    The region.

 Sets or returns the Smooth Amplitude, given the refernce of the Smooth amplitude.

   **Returns:**
    The amplitude object selected.

 Returns the propagating status of the load.

   **Returns:**
    The propagating status for example: if the load feature is created,
 it will return "CREATED"
 if the load feature is propagated from previous step,
 it will return "PROPAGATED"

 Sets or returns the amplitude, given the Tabular amplitude refrence.

   **Returns:**
    The amplitude object selected.

 Returns the type of the load.

   **Returns:**
    The type of the load.

 Sets or returns a boolean indicating whether amplitude
  is used in a load

   **Returns:**
    boolean specifying whether user defined amplitude is active.

 ## Methods

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the load is applied.

     iSupport
                 The CATIA Reference specifying the region to which the load is applied.

 Refer: CATIAReference , CATIAProduct

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iProduct
        The CATIA Product specifying the object to which the load is applied.

     iPublication
                 The CATIA Publication specifying the region to which the load is applied.

 Refer: CATIAPublication

 Creates a new support and adds it to the description of the Analysis Entity.

   **Parameters:**

     iReference
        The CATIA Reference specifying the object to which the load is applied.

     iSupport
        The CATIA Reference specifying the region to which the load is applied.

 Refer: CATIAReference
