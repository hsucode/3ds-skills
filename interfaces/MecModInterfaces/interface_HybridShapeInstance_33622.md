# HybridShapeInstance (Object)

***   The interface to access a CATIAHybridShapeInstance.***  

---

 ## Property Index
 
    [**InputsCount**](#InputsCount)
  Returns the number of Inputs.
 
    [**OutputsCount**](#OutputsCount)
  Returns the number of Outputs.
 
    [**ParametersCount**](#ParametersCount)
  Returns the number of Parameters.

 ## Method Index
 
    [**GetInput**](#GetInput)
  Gets an input of a hybrid shape instance by its name.
 
    [**GetInputData**](#GetInputData)
  Gets an input of a shape instance by its name.
 
    [**GetInputDataFromPosition**](#GetInputDataFromPosition)
  Gets an input of a hybrid shape instance from its position.
 
    [**GetInputFromPosition**](#GetInputFromPosition)
  Gets an input of a hybrid shape instance from its position.
 
    [**GetOutput**](#GetOutput)
  Gets a Ouput by its name.
 
    [**GetOutputFromPosition**](#GetOutputFromPosition)
  Gets a Ouput from its position.
 
    [**GetParameter**](#GetParameter)
  Gets a parameter of a hybrid shape instance by its name.
 
    [**GetParameterFromPosition**](#GetParameterFromPosition)
  Gets a parameter of a hybrid shape instance from its position.
 
    [**PutInput**](#PutInput)
  Defines an input of a hybrid shape instance.
 
    [**PutInputData**](#PutInputData)
  Defines an input of a shape instance.

 ## Properties   

 **Example:**
 The following example retrieves in inputsCount
 the number of Inputs of hybridShapeInstance:


 **Example:**
 The following example retrieves in outputsCount
 the number of Outputs of hybridShapeInstance:


 **Example:**
 The following example retrieves in parametersCount
 the number of parameters of hybridShapeInstance:


 ## Methods   

   **Parameters:**

     iName
      The name of the input of the hybrid shape instance

   **Returns:** 
       The input, if found
 
 **Example:**
 The following example tests if the input was found:


   **Parameters:**

     iName
      The name of the input of the shape instance

   **Returns:** 
       The input, if found
 
 **Example:**
 The following example tests if the input was found:


   **Parameters:**

     iPosition
      The position 

   **Returns:** 
       The input, if found
 
 **Example:**
 The following example tests if the input was found:


   **Parameters:**

     iPosition
      The position 

   **Returns:** 
       The input, if found
 
 **Example:**
 The following example tests if the input was found:


   **Parameters:**

     iName
      The name of the output of the shape instance

   **Returns:** 
    	 The output, if found
 
 **Example:**
 The following example tests if the output was found:


   **Parameters:**

     iPosition
      The position 

   **Returns:** 
    	 The output, if found
 
 **Example:**
 The following example tests if the output was found:


   **Parameters:**

     iName
      The name of the parameter of the hybrid shape instance

   **Returns:** 
    	 The parameter, if found
 
 **Example:**
 The following example tests if the parameter was found:


   **Parameters:**

     iPosition
      The position 

   **Returns:** 
       The parameter, if found
 
 **Example:**
 The following example tests if the parameter was found:


   **Parameters:**

     iName
      The input name
 
     iInput
      The element wich will be input of the hybrid shape instance
     
All types of 

 object are possibly supported. 
 **Example:**
 The following example defines the input of a hybrid shape instance
 The input will be a point and its name will be Input1. 


   **Parameters:**

     iName
      The input name
 
     iInput
      The element wich will be input of the shape instance
     
All types of 

 object are possibly supported. 
 **Example:**
 The following example defines the input of a shape instance
 The input will be a point and its name will be Input1. 


---
