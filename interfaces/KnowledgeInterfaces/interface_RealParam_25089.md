# RealParam (Object)

*** Represents the real parameter.***  

 The following example shows how to create it:

 The real parameter is the base object for dimensions.
 
   **See also:** 

---

 ## Property Index
 
    [**MaximumTolerance**](#MaximumTolerance)
  Returns or sets the value of the maximum tolerance of a parameter.
 
    [**MinimumTolerance**](#MinimumTolerance)
  Returns or sets the value of the minimum tolerance of a parameter.
 
    [**RangeMax**](#RangeMax)
  Returns or sets the value of the upper bound that
 the parameter object value can take.
 
    [**RangeMaxValidity**](#RangeMaxValidity)
  Returns or sets the type of the upper bound of
 the parameter.
 
    [**RangeMin**](#RangeMin)
  Returns or sets the value of the lower bound that
 the parameter object value can take.
 
    [**RangeMinValidity**](#RangeMinValidity)
  Returns or sets the type of the lower bound of
 the parameter.
 
    [**Value**](#Value)
  Returns or sets the value of the real parameter.

 ## Method Index
 
    [**GetEnumerateValues**](#GetEnumerateValues)
  Returns an array containing the different values that the real param can take
 in the case of multiple values.
 
    [**GetEnumerateValuesSize**](#GetEnumerateValuesSize)
  Returns the number of enumerate values.
 
    [**IsEqualTo**](#IsEqualTo)
  Tests the equality of the parameter value with a given value.
 
    [**SetEnumerateValues**](#SetEnumerateValues)
  Sets an array containing the different values that the real param can take
 in the case of multiple values.
 
    [**SuppressEnumerateValues**](#SuppressEnumerateValues)
  Resets the status of the object to a single value object.

 ## Properties   

 **Example:**
 
 This example sets the MaximumTolerance value to 0
 if its value is bigger than 0:


 **Example:**
 
 This example sets the MinumumTolerance value to 0
 if its value is bigger than 0:


 **Example:**
 
 This example sets the RangeMax value to 0
 if its value is smaller than 0:


 **Example:**
 
 This example sets the RangeMin value to 0
 if its value is bigger than 0:


 **Example:**
 
 This example sets the density value to 1
 if its value is greater than 2.5:


 ## Methods   

 **Example:**
 

   **Parameters:**

     iValueToCompare
      The value to compare the parameter value with

   **Returns:** 
    
 True
 If the current value of the parameter (the one get by the get_Value property, for dimensions
 notice that it is not the MKS value) is equal to the one given in argument.
 Notice that two values are considered as equal if their difference is insignificant faced with the
 two compared values. This method allows you to avoid problems due to computation errors.
 False
 If the two values are different.
