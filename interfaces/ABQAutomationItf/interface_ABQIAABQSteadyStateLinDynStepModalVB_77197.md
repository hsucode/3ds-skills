# ABQIAABQSteadyStateLinDynStepModalVB (Object)

*** Interface representing xxx.***

 **Role**: Components that implement
 ABQIAABQSteadyStateLinDynStepModal are ...

 Do not use the ABQIAABQSteadyStateLinDynStepModal interface for such and such

 ClassReference, Class#MethodReference, #InternalMethod...

 ## Property Index

    [**UseCompositeDampingData**](#UseCompositeDampingData)
  Sets or returns if the composite damping data is ued.

    [**UseDirectDampingData**](#UseDirectDampingData)
  Sets or returns if the direct damping data is ued.

    [**UseRayleighDampingData**](#UseRayleighDampingData)
  Sets or returns if the rayleigh damping data is ued.

    [**UseStructuralDampingData**](#UseStructuralDampingData)
  Sets or returns if the structural damping data is ued.

 ## Method Index

    [**AddCompositeDampingDataTable**](#AddCompositeDampingDataTable)
  Adds a composite damping data over ranges of Modes or Frequencies
 The number of values in both the parameters must
 match.

    [**AddDirectDampingDataTable**](#AddDirectDampingDataTable)
  Adds a direct damping data over ranges of Modes or Frequencies
 The number of values in all the three of the parameters must
 match.

    [**AddRayleighDampingDataTable**](#AddRayleighDampingDataTable)
  Adds a rayleigh damping data over ranges of Modes or Frequencies
 The number of values in all the four of the parameters must
 match.

    [**AddStructuralDampingDataTable**](#AddStructuralDampingDataTable)
  Adds a structural damping data over ranges of Modes or Frequencies
 The number of values in all the three of the parameters must
 match.

 ## Properties

 Sets or returns if the composite damping data is ued.

   **Returns:**
     A boolean specifying whether the composite damping data is ued.

 Sets or returns if the direct damping data is ued.

   **Returns:**
     A boolean specifying whether the direct damping data is ued.

 Sets or returns if the rayleigh damping data is ued.

   **Returns:**
     A boolean specifying whether the rayleigh damping data is ued.

 Sets or returns if the structural damping data is ued.

   **Returns:**
     A boolean specifying whether the structural damping data is ued.

 ## Methods

 Adds a composite damping data over ranges of Modes or Frequencies
 The number of values in both the parameters must
 match. If either list contains extra values, the extra values are discarded.
 Valid only for damping over ranges of Modes.

   **Parameters:**

     iColumn1
       The list of start modes.

     iColumn2
                The list of end modes.

 Adds a direct damping data over ranges of Modes or Frequencies
 The number of values in all the three of the parameters must
 match. If either list contains extra values, the extra values are discarded.

   **Parameters:**

     iDampingRange
        The range over which damping is defined.

     iColumn1
        For daming range = MODES - The list of start modes.

   For daming range = FREQUENCIES - The list of frequencies.

     iColumn2
                 For daming range = MODES - The list of end modes.

   For daming range = FREQUENCIES - The list of critical damping fraction.

     iColumn3
                 For daming range = MODES - The list of critical damping fraction.

   For daming range = FREQUENCIES - iColumn3 will be ignored if the damping range is FREQUENCIES.

 Adds a rayleigh damping data over ranges of Modes or Frequencies
 The number of values in all the four of the parameters must
 match. If either list contains extra values, the extra values are discarded.

   **Parameters:**

     iDampingRange
        The range over which damping is defined.

     iColumn1
        For daming range = MODES - The list of start modes.

   For daming range = FREQUENCIES - The list of frequencies.

     iColumn2
                 For daming range = MODES - The list of end modes.

   For daming range = FREQUENCIES - The list of alpha coefficients.

     iColumn3
                 For daming range = MODES - The list of alpha coefficients.

   For daming range = FREQUENCIES - The list of beta coefficients.

     iColumn4
                 For daming range = MODES - The list of beta coefficients.

   For daming range = FREQUENCIES - iColumn4 will be ignored if the damping range is FREQUENCIES.

 Adds a structural damping data over ranges of Modes or Frequencies
 The number of values in all the three of the parameters must
 match. If either list contains extra values, the extra values are discarded.

   **Parameters:**

     iDampingRange
        The range over which damping is defined.

     iColumn1
        For daming range = MODES - The list of start modes.

   For daming range = FREQUENCIES - The list of frequencies.

     iColumn2
                 For daming range = MODES - The list of end modes.

   For daming range = FREQUENCIES - The list of damping constant.

     iColumn3
                 For daming range = MODES - The list of damping constant.

   For daming range = FREQUENCIES - iColumn3 will be ignored if the damping range is FREQUENCIES.
