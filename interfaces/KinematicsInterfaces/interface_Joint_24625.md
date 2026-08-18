# Joint (Object)

*** Interface to manage the Joint object.***  

 Depending on their type, joints have parameters or not, representing length or angle:
 
 ## Property Index
 
    [**CurrentValue1**](#CurrentValue1)
  Gets the joint current value for first parameter.
 
    [**CurrentValue2**](#CurrentValue2)
  Gets the joint current value for second parameter.
 
    [**LowerLimit1**](#LowerLimit1)
  Gets or returns the lower limit of the joint, for the first parameter.
 
    [**LowerLimit2**](#LowerLimit2)
  Gets or returns the lower limit of the joint, for the second parameter.
 
    [**Type**](#Type)
  Returns the joint type.
 
    [**UpperLimit1**](#UpperLimit1)
  Gets or returns the upper limit of the joint, for the first parameter.
 
    [**UpperLimit2**](#UpperLimit2)
  Gets or returns the upper limit of the joint, for the second parameter.

 ## Method Index
 
    [**UnsetLowerLimit1**](#UnsetLowerLimit1)
  Unsets the lower limit of the joint, for the first parameter.
 
    [**UnsetLowerLimit2**](#UnsetLowerLimit2)
  Unsets the lower limit of the joint, for the second parameter.
 
    [**UnsetUpperLimit1**](#UnsetUpperLimit1)
  Unsets the upper limit of the joint, for the first parameter.
 
    [**UnsetUpperLimit2**](#UnsetUpperLimit2)
  Unsets the upper limit of the joint, for the second parameter.

 ## Properties   

   **Parameters:**

     oCurrentValue
    This property is read only because current value modification is done by solver

   **Parameters:**

     oCurrentValue
    This property is read only because current value modification is done by solver

   **Parameters:**

     iLimitValue
        The value for the limit
 When reading, an error is returned if the joint type has no such parameter, or if the limit is unset.

   **Parameters:**

     iLimitValue
        The value for the limit
 When reading, an error is returned if the joint type has no such parameter, or if the limit is unset.

   **Parameters:**

     oType
        The type of the joint
 This property is read only because the construction of the object depends on the type.

   **Parameters:**

     iLimitValue
        The value for the limit
 When reading, an error is returned if the joint type has no such parameter, or if the limit is unset.

   **Parameters:**

     iLimitValue
        The value for the limit
 When reading, an error is returned if the joint type has no such parameter, or if the limit is unset.

 ## Methods   

   **Parameters:**

     iLimitValue
        The value for the limit
 When reading, an error is returned if the joint type has no such parameter, or if the limit is unset.

   **Parameters:**

     iLimitValue
        The value for the limit

   **Parameters:**

     iLimitValue
        The value for the limit

   **Parameters:**

     iLimitValue
        The value for the limit

---
