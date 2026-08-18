# ABQHeatTransferStep (Object)

***   Represents an Abaqus heat transfer step (ABQHeatTransferStep) object.***

 **Role:** Access an Abaqus heat transfer step object or determine its properties.

 ## Property Index

    [**BoundaryConditions**](#BoundaryConditions)
  Returns the ABQBoundaryConditions container associated with the step.

    [**Deltmx**](#Deltmx)
  Sets or returns the maximum temperature change to be allowed in an
 increment during a transient heat transfer analysis.

    [**Description**](#Description)
  Sets or returns the description of the step.

    [**EndStepOnTempChange**](#EndStepOnTempChange)
  Sets or returns whether the step should end when steady state is reached.

    [**InitialInc**](#InitialInc)
 Sets or returns the initial increment size.

    [**Loads**](#Loads)
  Returns the ABQLoads container associated with the step.

    [**MaxInc**](#MaxInc)
 Sets or returns the maximum increment size if TimeIncrementationMethod=AUTO_INCREMENT.

    [**MaxNumInc**](#MaxNumInc)
  Sets or returns the maximum number of increments if TimeIncrementationMethod=AUTO_INCREMENT.

    [**MinInc**](#MinInc)
 Sets or returns the minimum increment size if TimeIncrementationMethod=AUTO_INCREMENT.

    [**Mxdem**](#Mxdem)
 Sets or returns the maximum allowable emissivity change with temperature
 and field variables during an increment.

    [**Response**](#Response)
  Sets or returns the response type.

    [**TimeIncrementationMethod**](#TimeIncrementationMethod)
 Sets or returns the incrementation type.

    [**TimePeriod**](#TimePeriod)
  Sets or returns the step time.

 ## Properties

 Returns the ABQBoundaryConditions container associated with the step.
 This example retrieves the ABQBoundaryConditions container abqBCs.

 Sets or returns the maximum temperature change to be allowed in an
 increment during a transient heat transfer analysis.

   **Returns:**
    Maximum temperature change to be allowed in an increment

 Sets or returns the description of the step.

   **Returns:**
    The description of the step

 Sets or returns whether the step should end when steady state is reached. A value of true indicates that the step will end.

   **Returns:**
    A boolean indicating whether the step will end when steady state is reached

Sets or returns the initial increment size.

   **Returns:**
    The initial increment size

 Returns the ABQLoads container associated with the step.
 The following example retrieves the ABQLoads container abqLoads:

Sets or returns the maximum increment size if TimeIncrementationMethod=AUTO_INCREMENT.

   **Returns:**
    The maximum increment size

 Sets or returns the maximum number of increments if TimeIncrementationMethod=AUTO_INCREMENT.

   **Returns:**
    The maximum number of increments

Sets or returns the minimum increment size if TimeIncrementationMethod=AUTO_INCREMENT.

   **Returns:**
    The minimum increment size

Sets or returns the maximum allowable emissivity change with temperature
 and field variables during an increment.

   **Returns:**
    The maximum allowable emissivity change

 Sets or returns the response type.

   **Returns:**
    The response type

Sets or returns the incrementation type.

   **Returns:**
    The incrementation type

 Sets or returns the step time.

   **Returns:**
    The step time
