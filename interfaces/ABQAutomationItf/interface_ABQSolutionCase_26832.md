# ABQSolutionCase (Object)

*** Represents an Abaqus solution case (ABQSolutionCase) object.***

 ## Property Index

    [**AnalysisImages**](#AnalysisImages)
  Returns the analysis images associated with this solution case.

    [**SolutionSteps**](#SolutionSteps)
  Returns the Abaqus solution steps associated with this solution case.

 ## Method Index

    [**CreateImage**](#CreateImage)
  Creates a new image under this solution case.

    [**SetStepIncrementNumber**](#SetStepIncrementNumber)
  Sets step and increment number for an image.

 ## Properties

 Returns the analysis images associated with this solution case.

   **Returns:**
    The collection of analysis images. **Example:**

 The following example retrieves the analysis images
 collection AnalysisImages in ListSolutionCaseImages.

 Returns the Abaqus solution steps associated with this solution case.

   **Returns:**
    The collection of solution steps. **Example:**

 The following example retrieves the Abaqus solution steps
 collection SolutionSteps in ListSolutionSteps.

 ## Methods

 Creates a new image under this solution case.

   **Parameters:**

     iImageName
    The name of the image to create.

     iHideExistingImages
    To deactivate or not all the activated images before create the new image.

     iStepNumber
    Step number to be set in created image.

     iIncrementNumber
    Increment number to be set in created image.

   **Returns:**
    The created Analysis Image

   Example:

 Sets step and increment number for an image.

This is done related to an existing image

   **Parameters:**

     iStepNumber
     The step number to select
     iIncrementNumber
     The increment number to select
