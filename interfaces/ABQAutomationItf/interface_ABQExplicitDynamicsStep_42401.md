# ABQExplicitDynamicsStep (Object)

   Represents an Abaqus explicit dynamics step (ABQExplicitDynamicsStep)
 object.

 **Role:** Access an Abaqus explicit dynamics step object or
 determine its properties.

 ## Property Index

    [**AutoTimeIncrementMethod**](#AutoTimeIncrementMethod)
  Sets or returns the automatic time increment estimator method.

    [**BoundaryConditions**](#BoundaryConditions)
  Returns the ABQBoundaryConditions container associated with
 the step.

    [**Description**](#Description)
 Sets or returns the description of the Abaqus explicit dynamics step.

    [**Fields**](#Fields)
  Returns the ABQFields container associated with the step.

    [**FixedTimeIncrementMethod**](#FixedTimeIncrementMethod)
  Sets or returns the fixed time increment method.

    [**Loads**](#Loads)
  Returns the ABQLoads container associated with the step.

    [**MaximumTimeIncrementLimit**](#MaximumTimeIncrementLimit)
  Sets or returns the maximum time increment limit.

    [**NLGeom**](#NLGeom)
  Sets or returns whether the geometry remains linear during the analysis.

    [**TimeIncrementationMethod**](#TimeIncrementationMethod)
  Sets or returns the type of the incrementation during the step.

    [**TimePeriod**](#TimePeriod)
  Sets or returns the total time period of the Abaqus explicit dynamics step.

    [**TimeScalingFactor**](#TimeScalingFactor)
  Sets or returns the time scaling factor.

    [**UserDefinedTimeIncrementValue**](#UserDefinedTimeIncrementValue)
  Sets or returns the user-defined time increment value.

 ## Properties

 Sets or returns the automatic time increment estimator method.
 Applies only when TimeIncrementationMethod is AUTO_INCREMENT.

 Returns the ABQBoundaryConditions container associated with
 the step.
 This example retrieves the ABQBoundaryConditions container
 `abqBCs`.

Sets or returns the description of the Abaqus explicit dynamics step.

   **Returns:**
    The description of the Abaqus explicit dynamics step.

 Returns the ABQFields container associated with the step.
 This example retrieves the ABQFields container
 `abqFields`.

 Sets or returns the fixed time increment method.
 Applies only when TimeIncrementationMethod is FIXED_INCREMENT.
 If the method is set to ABQ_FTI_USER_DEFINED, the
 UserDefinedTimeIncrementValue property must be set to
 specifiy the time increment value.

 Returns the ABQLoads container associated with the step.
 The following example retrieves the ABQLoads container
 `abqLoads`:

 Sets or returns the maximum time increment limit.
 Applies only when TimeIncrementationMethod is AUTO_INCREMENT.
 Zero specifies that the maximum time increment is unlimited.

   **Returns:**
    The maximum time increment limit.

 Sets or returns whether the geometry remains linear during the analysis. A value of true indicates that the geometry remains linear.

   **Returns:**
    A boolean specifying whether the geometry remains linear during the analysis.

 Sets or returns the type of the incrementation during the step.

   **Returns:**
    The type of the incrementation

 Sets or returns the total time period of the Abaqus explicit dynamics step.

   **Returns:**
    The total time period of the Abaqus explicit dynamics step.

 Sets or returns the time scaling factor.

 Sets or returns the user-defined time increment value.
 Applies only when FixedTimeIncrementMethod is set to
 ABQ_FTI_USER_DEFINED.
