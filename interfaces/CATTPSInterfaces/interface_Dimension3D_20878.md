# Dimension3D (Object)

*** Interface Managing Semantic Dimension.***  

---

 ## Method Index
 
    [**ControledRadius**](#ControledRadius)
  Get the Dimension on the Controled Radius interface.
 
    [**DimensionLimit**](#DimensionLimit)
  Gets the Dimension on the DimensionLimit interface.
 
    [**DimensionPattern**](#DimensionPattern)
  Gets the Dimension on the DimensionPattern interface.
 
    [**EnvelopCondition**](#EnvelopCondition)
  Gets the Dimension on the EnvelopCondition interface.
 
    [**Get2dAnnot**](#Get2dAnnot)
  Retrieves Drafting Dimension.
 
    [**HasAControledRadius**](#HasAControledRadius)
  Checks if the Dimension has a Controled Radius.
 
    [**HasAnEnvelopCondition**](#HasAnEnvelopCondition)
  Checks if the Annotation has an Envelop Condition.
 
    [**HasDimensionLimit**](#HasDimensionLimit)
  Checks if the Dimension has a Dimension Limit.
 
    [**IsADimensionPattern**](#IsADimensionPattern)
  Checks if the Semantic Dimension is a Dimension Pattern.
 
    [**MoveValue**](#MoveValue)
  Moves the dimension value at a given point.

 ## Methods   

   **Parameters:**

     oContRadius
      The Controled Radius.

   **Parameters:**

     oDimLim
      The Dimension Limits.

   **Parameters:**

     oDimPatt
      The Dimension Pattern.

   **Parameters:**

     oEnvCond
      The Envelop Condition.

   **Parameters:**

     oDim
      The Drafting Dimension.

   **Parameters:**

     oHasConRad
    
 - TRUE: The dimension has a Controled Radius 
 - FALSE: The dimension has not a Controled Radius

   **Parameters:**

     oHasEnvCond
    
 - TRUE: The dimension has an Envelop Condition
 - FALSE: The dimension has not an Envelop Condition 

   **Parameters:**

     oHasDimLim
    
 - TRUE: Dimension Limit exists
 - FALSE: Dimension Limit does not exist

   **Parameters:**

     oIsADimPatt
    
 - TRUE: The dimension is a Dimension Pattern 
 - FALSE: The dimension is not a Dimension Pattern

   **Returns:** 
    HRESULT  error returned code
  If the modification of the vertical offset value can not be performed because 
  the parameter is locked in the current standard, the method return  HRESULT = S_READ_ONLY. 
 
   **Parameters:**

     X
     Point abscissa on which the dimension value will be positionned.
 
     Y
     Point ordinate on which the dimension value will be positionned.
 
     SubPart
     Defines which part of the dimension should be moved 
    
 -1 = Value (vertical move is take account according ptPos coordinates)
    
  0 = Both dimension line and value
    
  1 = Value
    
  2 = Dimension line 
    
  3 = Secondary part
    
  4 = Secondary part and value
    
  5 = Secondary part and dimension line
    
  6 = Secondary part, dimension line and value
    
  7 = Value leader (for dimension line with leader one part or two parts)
 
     DimAngleBehavior
     Defines angle dimension line behavior.
    
  0 = Sector angle is switched when ptPos is in opposite sector (Default)
    
  1 =  Sector angle is kept what ever ptPos placement
 
 **Example:**
 
 This example move dimension value MyDimension path.


---
