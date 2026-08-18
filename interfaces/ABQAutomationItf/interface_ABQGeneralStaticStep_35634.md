# ABQGeneralStaticStep (Object)

***   Represents an Abaqus general static step (ABQGeneralStaticStep) object.***

 **Role:** Access an Abaqus general static step object or determine its properties.

 ## Property Index

    [**BoundaryConditions**](#BoundaryConditions)
  Returns the ABQBoundaryConditions container associated with the step.

    [**Description**](#Description)
 Returns or sets the description of the Abaqus general static step.

    [**EnergyFraction**](#EnergyFraction)
 Returns or sets the EnergyFraction if the stabilization method is DISSIPATION.

    [**Fields**](#Fields)
  Returns the ABQFields container associated with the step.

    [**InitialInc**](#InitialInc)
 Returns or sets the size of the initial increment.

    [**Loads**](#Loads)
  Returns the ABQLoads container associated with the step.

    [**MaxInc**](#MaxInc)
 Returns or sets the maximum increment if the type of the incrementation is set to AUTO_INCREMENT.

    [**MaxNumInc**](#MaxNumInc)
 Returns or sets the maximum number of increments if the type of the incremention is set to AUTO_INCREMENT.

    [**MinInc**](#MinInc)
  Returns or sets the minimum increment if the type of the incrementation is set to AUTO_INCREMENT.

    [**NLGeom**](#NLGeom)
  Returns or sets whether the geometry remains linear during the analysis.

    [**Stabilization**](#Stabilization)
  Returns a boolean indicating whether the stabilization option was selected.

    [**StabilizationMagnitude**](#StabilizationMagnitude)
 Sets and Returns the damping factor if the stabilization method is FACTOR.

    [**StabilizationMethod**](#StabilizationMethod)
  Returns or sets the stabilization method if the Stabilization option is selected.

    [**TimeIncrementationMethod**](#TimeIncrementationMethod)
  Returns or sets the type of the incrementation during the step.

    [**TimePeriod**](#TimePeriod)
  Returns or sets the total time period of the Abaqus general static step.

 ## Properties

 Returns the ABQBoundaryConditions container associated with the step.
 This example retrieves the ABQBoundaryConditions container abqBCs.

Returns or sets the description of the Abaqus general static step.

   **Returns:**
    The description of the Abaqus general static step.

Returns or sets the EnergyFraction if the stabilization method is DISSIPATION.

   **Returns:**
    The energy fraction.

 Returns the ABQFields container associated with the step.
 This example retrieves the ABQFields container abqFields.

Returns or sets the size of the initial increment.

   **Returns:**
    The initial increment size.

 Returns the ABQLoads container associated with the step.
 The following example retrieves the ABQLoads container abqLoads:

Returns or sets the maximum increment if the type of the incrementation is set to AUTO_INCREMENT.

   **Returns:**
    The maximum increment.

Returns or sets the maximum number of increments if the type of the incremention is set to AUTO_INCREMENT.

   **Returns:**
    The maximum number of increments.

 Returns or sets the minimum increment if the type of the incrementation is set to AUTO_INCREMENT.

   **Returns:**
    The minimum increment.

 Returns or sets whether the geometry remains linear during the analysis. A value of true indicates that the geometry remains linear.

   **Returns:**
    A boolean specifying whether the geometry remains linear during the analysis.

 Returns a boolean indicating whether the stabilization option was selected.

   **Returns:**
    The stabilization status.
 The following example returns the status of the stabilization option bFlag in the general static step generalstaticstep.

Sets and Returns the damping factor if the stabilization method is FACTOR.

   **Returns:**
    The damping factor.

 Returns or sets the stabilization method if the Stabilization option is selected.

   **Returns:**
    The stabilization method

 Returns or sets the type of the incrementation during the step.

   **Returns:**
    The type of the incrementation.

 Returns or sets the total time period of the Abaqus general static step.

   **Returns:**
    The total time period of the Abaqus general static step.
