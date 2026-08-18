# SWKAnthro (Object)

***  This interface manages the anthropometry of the manikin.***  

 It provides
  access to the anthropometry data (variables, sex...)
---

 ## Property Index
 
    [**ConstructionType**](#ConstructionType)
  Return or sets the construction type of the manikin.
 
    [**Gender**](#Gender)
  Returns or sets the gender of the manikin.
 
    [**InterpolationMethod**](#InterpolationMethod)
  Returns or sets the interpolation.
 
    [**LimitBound**](#LimitBound)
  Returns or sets the population accommodation, in terms of a limit bound.
 
    [**NumberOfVariables**](#NumberOfVariables)
  Returns the number of variables contained in this anthropometry.
 
    [**Population**](#Population)
  Return or sets the Population of the manikin.
 
    [**PopulationAccommodation**](#PopulationAccommodation)
  Returns or sets the population accommodation.

 ## Method Index
 
    [**GetVariableAtIndex**](#GetVariableAtIndex)
  Returns the variable at the specified index.
 
    [**GetVariableFromUsNumber**](#GetVariableFromUsNumber)
  Returns the variable from a specified us number.
 
    [**Reset**](#Reset)
  Reset the anthtropometry.

 ## Properties   

 ## Methods   

   **Parameters:**

     piIndex
    The index of the variable to retrieve.

   **Parameters:**

     piRefNumber
    The reference number of the variable to retrieve (ex.: 3 for us3, 100 for us100, etc).
