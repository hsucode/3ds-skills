# ABQMechConnBehavior (Object)

***   Represents an Abaqus mechanical connection behavior (ABQMechConnBehavior) object.***

 **Role:** Access an Abaqus mechanical connection behaviour object or determine its properties.

 ## Property Index

    [**AllowSeparation**](#AllowSeparation)
  Sets or returns the seperation status for the hard contact pressure overclosure.

    [**ApplyUserSubroutine**](#ApplyUserSubroutine)
  Sets or returns the user subroutine flag.

    [**AugmentedLagrange**](#AugmentedLagrange)
  Sets or returns the augmented lagrange formulation in a mechanical connection.

    [**ClearanceContactPressureValue**](#ClearanceContactPressureValue)
  Sets or returns the clearance at which contact pressure is zero in a mechanical connection.

    [**ContactStiffness**](#ContactStiffness)
  Sets or returns the contact stiffness type hard contact pressure overclosure.

    [**ContactStiffnessScaleFactorValue**](#ContactStiffnessScaleFactorValue)
  Sets or returns the contact stiffness scale factor value in a mechanical connection.

    [**ContactStiffnessValue**](#ContactStiffnessValue)
  Sets or returns the contact stiffness value for hard contact pressure overclosure.

    [**Description**](#Description)
  Sets or returns the description.

    [**Formulation**](#Formulation)
  Sets or returns the formulation in a mechanical connection.

    [**FrictionCoefficient**](#FrictionCoefficient)
 Sets or returns the friction coefficient if the formulation is PENALTY.

    [**MaxStiffness**](#MaxStiffness)
  Sets or returns the contact stiffness type hard contact pressure overclosure.

    [**MaxStiffnessValue**](#MaxStiffnessValue)
  Sets or returns the max stiffness value for mechanical connection.

    [**PenaltyMethod**](#PenaltyMethod)
  Sets or returns the penalty method formulation in a mechanical connection.

    [**PressureOverclosure**](#PressureOverclosure)
  Sets or returns the pressure overclosure in a mechanical connection.

 ## Method Index

    [**AddPressureOverclosureTable**](#AddPressureOverclosureTable)
  Adds a list of tabular pressure overclosure in the connection behavior.

    [**GetPressureOverclosureTable**](#GetPressureOverclosureTable)
  Returns a list of tabular pressure overclosure in connection behavior.

 ## Properties

 Sets or returns the seperation status for the hard contact pressure overclosure.

   **Returns:**
     A boolean specifying whether seperation status is on or off.

 Sets or returns the user subroutine flag.

   **Returns:**
     A boolean specifying whether a user subroutine will be applied.

 Sets or returns the augmented lagrange formulation in a mechanical connection.

   **Returns:**
     A boolean specifying whether augmented lagrange formulation is applied.

 Sets or returns the clearance at which contact pressure is zero in a mechanical connection.

   **Returns:**
    clearance at which contact pressure is zero.

 Sets or returns the contact stiffness type hard contact pressure overclosure.

   **Returns:**
    The contact stiffness **
Legal values**:

  DEFAULT
  STIFF_VALUE

 Sets or returns the contact stiffness scale factor value in a mechanical connection.

   **Returns:**
    contact stiffness scale factor value.

 Sets or returns the contact stiffness value for hard contact pressure overclosure.

   **Returns:**
    The stiffness value.

 Sets or returns the description.

   **Returns:**
    The description of the step.

 Sets or returns the formulation in a mechanical connection.

   **Returns:**
    The formulation. **
Legal values**:

  FRICTIONLESS
  PENALTY

Sets or returns the friction coefficient if the formulation is PENALTY.

   **Returns:**
    The friction coefficient.

 Sets or returns the contact stiffness type hard contact pressure overclosure.

   **Returns:**
    The contact stiffness **
Legal values**:

  DEFAULT
  STIFF_VALUE

 Sets or returns the max stiffness value for mechanical connection.

   **Returns:**
    The stiffness value.

 Sets or returns the penalty method formulation in a mechanical connection.

   **Returns:**
     A boolean specifying whether penalty method formulation is applied.

 Sets or returns the pressure overclosure in a mechanical connection.

   **Returns:**
    The pressure overclosure. **
Legal values**:

  HARD
  EXPONENTIAL
  LINEAR
  TABULAR

 ## Methods

 Adds a list of tabular pressure overclosure in the connection behavior.
 The number of values in both of the parameters should
 match. If either list contains extra values, the extra values are discarded.

   **Parameters:**

     iPressure
        The list of pressure values.

     iOverclosure
      The  list of overclosures.

 Returns a list of tabular pressure overclosure in connection behavior.

   **Parameters:**

     oPressure
        The list of pressure values.

     oOverclosure
                 The  list of overclosures.
