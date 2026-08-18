# ABQSolutionStep (Object)

*** Represents an Abaqus solution step (ABQSolutionStep) object.***

 ## Property Index

    [**AnalysisImages**](#AnalysisImages)
  Returns the analysis images associated with this solution step.

 ## Method Index

    [**CreateImage**](#CreateImage)
  Creates a new image under this solution step.

    [**SetIncrementOrModeNumber**](#SetIncrementOrModeNumber)
  Sets increment number for an image.

 ## Properties

 Returns the analysis images associated with this solution step.

   **Returns:**
    The collection of analysis images. **Example:**

 The following example retrieves the analysis images
 collection AnalysisImages in ListSolutionStepImages.

 ## Methods

 Creates a new image under this solution step.

   **Parameters:**

     iImageName
    The name of the image to create.

     iHideExistingImages
    To deactivate or not all the activated images before create the new image.

     iIncrOrModeNumber
    Increment or mode (for frequency step) number to be set in created image.

   **Returns:**
    The created Analysis Image

   Example:

 Sets increment number for an image.

This is done related to an existing image

   **Parameters:**

     iIncrOrModeNumber
     The increment or mode (for frequency step) number to select
