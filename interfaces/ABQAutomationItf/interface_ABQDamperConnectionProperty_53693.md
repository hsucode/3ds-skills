# ABQDamperConnectionProperty (Object)

*** Represents an Abaqus Damper connection property (ABQDamper) object.***

 **Role:**Access an Abaqus Damper connection property object or determine its properties.

 ## Property Index

    [**Axis_sys**](#Axis_sys)
  Sets or returns the axis system in the Damper connection property.

    [**DamperDef**](#DamperDef)
  Sets or returns the definition of Damper.

    [**DamperType**](#DamperType)
  Sets or returns the type of Damper.

 ## Method Index

    [**AddSupportFromReference**](#AddSupportFromReference)
  Adds support to the Damper connection property.

    [**GetLinearDamping**](#GetLinearDamping)
  Gets the linear damping value of the Damper given the degree of freedom.

    [**GetNonLinearDamping**](#GetNonLinearDamping)
  Gets the non-linear damping value of the Damper in the form of array, given the degree of freedom.

    [**ReadDampingDataFromFile**](#ReadDampingDataFromFile)
  Reads damping data from a text file for a damper connection property.

    [**RemoveAxisSystem**](#RemoveAxisSystem)

    [**RemoveDof**](#RemoveDof)
  Unsets the linear damping value of the Damper for given degree of freedom.

    [**SetLinearDamping**](#SetLinearDamping)
  Sets the linear damping value of the Damper given the degree of freedom.

    [**SetNonLinearDamping**](#SetNonLinearDamping)
  Sets the non-linear damping value of the Damper in the form of array, given the degree of freedom.

 ## Properties

 Sets or returns the axis system in the Damper connection property.

   **Returns:**
    The object of axis system.

 Sets or returns the definition of Damper.

   **Returns:**
    the Definition of Damper. **
Legal values**:

 ABQ_LINE
 ABQ_NON_LINEAR

 Sets or returns the type of Damper.

   **Returns:**
    The type of Damper. **
Legal values**:

 AXIAL
 GENERAL

 ## Methods

 Adds support to the Damper connection property.

   **Parameters:**

     iReference
        The CATIA Reference specifying the region to which the Damper connection property is applied.

     iSupport
        The CATIA Reference specifying the region to which the Damper connection property is applied.

 Refer: CATIAReference

 Gets the linear damping value of the Damper given the degree of freedom.

   **Parameters:**

     iDof
      The degree of freedom for which damping is asked.

 **
Legal values**:

 U1_DOF
 U2_DOF
 U3_DOF
 UR1_DOF
 UR2_DOF
 UR3_DOF

     oDampingValue
        The Dampingvalue.

 Gets the non-linear damping value of the Damper in the form of array, given the degree of freedom.

   **Parameters:**

     iDof
      The degree of freedom for which damping is asked.

 **
Legal values**:

 U1_DOF
 U2_DOF
 U3_DOF
 UR1_DOF
 UR2_DOF
 UR3_DOF

     oForceArray
        The array of force values.

     oVelocityArray
        The array of velocity values.

 Refer: CATSafeArrayVariant

 Reads damping data from a text file for a damper connection property.

   **Parameters:**

     iDof
      The degree of freedom for which damping data is asked.

 **
Legal values**:

 U1_DOF
 U2_DOF
 U3_DOF
 UR1_DOF
 UR2_DOF
 UR3_DOF

     iFileName
        The complete path of the text file which contains the damping data.

 Unsets the linear damping value of the Damper for given degree of freedom.

   **Parameters:**

     iDof
      The degree of freedom for which damping is set.

 **
Legal values**:

 U1_DOF
 U2_DOF
 U3_DOF
 UR1_DOF
 UR2_DOF
 UR3_DOF

 Sets the linear damping value of the Damper given the degree of freedom.

   **Parameters:**

     iDof
      The degree of freedom for which damping is set.

 **
Legal values**:

 U1_DOF
 U2_DOF
 U3_DOF
 UR1_DOF
 UR2_DOF
 UR3_DOF

     iDampingValue
        The Dampingvalue.

 Sets the non-linear damping value of the Damper in the form of array, given the degree of freedom.

   **Parameters:**

     iDof
      The degree of freedom for which damping is asked.

 **
Legal values**:

 U1_DOF
 U2_DOF
 U3_DOF
 UR1_DOF
 UR2_DOF
 UR3_DOF

     iForceArray
        The array of force values.

     iVelocityArray
        The array of displacement values.

   The value in velocity array must be greater than previous value .

 Refer: CATSafeArrayVariant
