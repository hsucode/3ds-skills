# ABQFHOutputRequest (Object)

***   Represents the base interface for field and history output request objects.***

 **Role:** The ABQFHOutputRequest interface manages the common properties of field and history output requests.

 ## Property Index

    [**EquallySpacedIncr**](#EquallySpacedIncr)
  For explicit dynamic step: Sets request for output results at equally spaced increments.

    [**EveryXIncrOfTime**](#EveryXIncrOfTime)
  For explicit dynamic step: Sets request for output results at every specified units of time.

    [**OutputAtDefOrAllSecPts**](#OutputAtDefOrAllSecPts)
  Sets request for output results at section points.

    [**PreSelectDefaultOrAll**](#PreSelectDefaultOrAll)
  Sets request for results for preselect default or ALL variables.

    [**SpecifiedModes**](#SpecifiedModes)
  For frequency step: Sets request for output results at specified modes.

    [**SpecifiedOutputVariables**](#SpecifiedOutputVariables)
  Sets the specified variables for which results are requested.

    [**SpecifiedSecPts**](#SpecifiedSecPts)
  Sets request for output results at specified section points.

    [**TimingFlag**](#TimingFlag)
  Returns or sets a flag for output at approximate or exact times.

 ## Method Index

    [**SetOutputAtAllModes**](#SetOutputAtAllModes)
  For frequency step: Sets request for output results at all modes.

 ## Properties

 For explicit dynamic step: Sets request for output results at equally spaced increments.

   **Parameters:**

     iAtEquallySpacedIncr
       The increment number which allows the user to set output results at this interval

 For explicit dynamic step: Sets request for output results at every specified units of time.

   **Parameters:**

     iAtEveryXIncr
       The time interval which allows the user to set output results at this interval

 Sets request for output results at section points.

   **Parameters:**

     iOutputAtSecPts
       The option to request output results at section points: Default or All
 **
Legal values**:

 "ABQDEFAULTSECPTS"
 "ABQALLSECPTS"

 Sets request for results for preselect default or ALL variables.

   **Parameters:**

     iOutputVarType
       The option to request output results for set of variables: Preselected or All
 **
Legal values**:

 "ABQPRESELECTDEFVAR"
 "ABQALLVAR"

 For frequency step: Sets request for output results at specified modes.

   **Parameters:**

     iSpecifiedModes
       The list of modes for which output is requested

 Sets the specified variables for which results are requested.

   **Parameters:**

     iVariableNameBSTR
       The list of variables for which output is requested
    For example: If user wants to request output for variables 'U' and 'S',
    then iVariableNameBSTR will be "U, S"

 Sets request for output results at specified section points.

   **Parameters:**

     iSpecifiedSecPts
       The list of section points at which output is requested

 Returns or sets a flag for output at approximate or exact times.
 A true value indicates that request for output results at approximate times and
 a false value for output results at exact times.

   **Returns:**
    A boolean specifying whether request for output results at approximate or exact times.

 ## Methods

 For frequency step: Sets request for output results at all modes.
