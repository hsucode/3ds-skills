# ABQIAABQSteadyStateLinDynStepBasicVB (Object)

*** Interface representing xxx.***

 **Role**: Components that implement
 ABQIAABQSteadyStateLinDynStepBasic are ...

 Do not use the ABQIAABQSteadyStateLinDynStepBasic interface for such and such

 ClassReference, Class#MethodReference, #InternalMethod...

 ## Property Index

    [**BoundaryConditions**](#BoundaryConditions)
  Returns the ABQBoundaryConditions container associated with the step.

    [**Description**](#Description)
 Returns or sets the description of the Abaqus steady state dynamic step.

    [**IntervalType**](#IntervalType)
  Returns or sets  Interval Type.

    [**Loads**](#Loads)
  Returns the ABQLoads container associated with the step.

    [**ScaleType**](#ScaleType)
  Returns or sets  Scale Type.

 ## Method Index

    [**AddFrequencyDataTable**](#AddFrequencyDataTable)
  Adds a list of frequency,  real and imaginary
 The number of values in all the four of the parameters must
 match.

    [**AddGlobalDamping**](#AddGlobalDamping)
  Returns or sets  Global Damping values.

 ## Properties

 Returns the ABQBoundaryConditions container associated with the step.
 This example retrieves the ABQBoundaryConditions container abqBCs.

Returns or sets the description of the Abaqus steady state dynamic step.

   **Returns:**
    The description of the Abaqus steady state dynamic step.

 Returns or sets  Interval Type.

   **Returns:**
    The Interval Type.
 This example sets the Interval Type as Eigenvalue for  abqSSDStep

 Returns the ABQLoads container associated with the step.
 The following example retrieves the ABQLoads container abqLoads:

 Returns or sets  Scale Type.

   **Returns:**
    The Scale Type.
 This example sets the Scale Type as Logarithmic for  abqSSDStep

 ## Methods

 Adds a list of frequency,  real and imaginary
 The number of values in all the four of the parameters must
 match. If either list contains extra values, the extra values are discarded.

   **Parameters:**

     iLwrFrequency
        The list of lower frequencies.

     iUprFrequency
        The list of upper frequencies.

     iNbPoints
                 The  list of number of points.

     iBias
                 The  list of bias.

 Returns or sets  Global Damping values.

   **Returns:**
    Global Damping values.
