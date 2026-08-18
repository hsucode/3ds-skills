# IntParam (Object)

*** Represents the integer parameter.***  

 The following example shows how to create it: 

""---

 ## Property Index
 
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
  Returns or sets the value of the integer parameter.

 ## Method Index
 
    [**GetEnumerateValues**](#GetEnumerateValues)
  Returns an array containing the different values that the int param can take
 in the case of multiple values.
 
    [**GetEnumerateValuesSize**](#GetEnumerateValuesSize)
  Returns the number of enumerate values.
 
    [**SetEnumerateValues**](#SetEnumerateValues)
  Sets an array containing the different values that the real param can take
 in the case of multiple values.
 
    [**SuppressEnumerateValues**](#SuppressEnumerateValues)
  Resets the status of the object to a single value object.

 ## Properties   

 **Example:**
 
 This example sets the RangeMax value to 0
 if its value is smaller than 0:


 **Example:**
 
 This example sets the RangeMin value to 0
 if its value is bigger than 0:


 **Example:**
 
 This example sets the year value to 0
 if its value is equal to 2000:


 ## Methods   

 **Example:**
