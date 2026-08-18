# ABQFrequencyStep (Object)

***   Represents an Abaqus frequency step (ABQFrequencyStep) object.***

 **Role:** Access an Abaqus frequency step object or determine its properties.

 ## Property Index

    [**BoundaryConditions**](#BoundaryConditions)
  Returns the ABQBoundaryConditions container associated with the step.

    [**Description**](#Description)
 Returns or sets the description of the Abaqus general static step.

    [**EigensolverValue**](#EigensolverValue)
  Returns or sets Eigensolver Value.

    [**FrequencyShift**](#FrequencyShift)
  Returns or sets frequency shift value.

    [**Loads**](#Loads)
  Returns the ABQLoads container associated with the step.

    [**MaximumFrequency**](#MaximumFrequency)
  Returns or sets  maximum frequency value.

    [**MinimumFrequency**](#MinimumFrequency)
  Returns or sets  minimum frequency value.

    [**NormalizationValue**](#NormalizationValue)
  Returns or sets Normalization Value.

    [**RequestedModesOption**](#RequestedModesOption)
  Sets or returns the requested modes option.

    [**RequestedModesValue**](#RequestedModesValue)
  Returns or sets  requested modes value.

    [**ResidualModeReqBoolean**](#ResidualModeReqBoolean)
  Returns or sets Residual Mode Request Boolean Value.

    [**SIMArchitectureReqBoolean**](#SIMArchitectureReqBoolean)
  Returns or sets SIM Architecture Request Boolean Value.

 ## Method Index

    [**AddResidualModeRegion**](#AddResidualModeRegion)
  Adds the Residual Mode Region.

    [**AddResidualModeRegionDOF**](#AddResidualModeRegionDOF)
  Adds the Residual Mode Region DOF.

 ## Properties

 Returns the ABQBoundaryConditions container associated with the step.
 This example retrieves the ABQBoundaryConditions container abqBCs.

Returns or sets the description of the Abaqus general static step.

   **Returns:**
    The description of the Abaqus general static step.

 Returns or sets Eigensolver Value.

   **Returns:**
    The Eigensolver Value.
 This example sets eigensolver as Lanczos abqFreqStep

 Returns or sets frequency shift value.

   **Returns:**
    The frequency shift value.
 This example sets the maximum frequency  for  abqFreqStep

 Returns the ABQLoads container associated with the step.
 The following example retrieves the ABQLoads container abqLoads:

 Returns or sets  maximum frequency value.

   **Returns:**
    The maximum frequency value.
 This example sets the maximum frequency  for  abqFreqStep

 Returns or sets  minimum frequency value.

   **Returns:**
    The minimum frequency value.
 This example sets the minimum frequency for  abqFreqStep

 Returns or sets Normalization Value.

   **Returns:**
    The Normalization Value.
 This example sets Normalization as Displacement abqFreqStep

 Sets or returns the requested modes option.

   **Returns:**
    The option of requested modes.
 This example sets the requested modes option for  abqFreqStep
 job to every increment.

 Returns or sets  requested modes value.
 This is only valid if RestartRequestOption is ABQ_VALUE

   **Returns:**
    The requested modes value.
 This example sets the requested modes for  abqFreqStep

 Returns or sets Residual Mode Request Boolean Value.

   **Returns:**
    The Residual Mode Request Boolean Value.

 Returns or sets SIM Architecture Request Boolean Value.

   **Returns:**
    The SIM Architecture Request Boolean Value.

 ## Methods

 Adds the Residual Mode Region.

   **Parameters:**

     iProduct
        The CATIAProduct specifying the positioning object.

     iSupport
      The CATIAReference specifying the object that is being pointed to.

 Adds the Residual Mode Region DOF.

   **Parameters:**

     iDOF
        The DOF.

     iIndex
      The index at which the DOF is being set.
