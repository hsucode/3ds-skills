# DrawingDimension (Object)

***   Represents a drawing dimension in a Drawing view.***  

 Returns sub parts of dimension: Extension lines, dimension line and dimension value.---

 ## Property Index
 
    [**CumulateMode**](#CumulateMode)
  Returns cumulate mode or not.
 
    [**DimStatus**](#DimStatus)
  Returns or sets status of dimension.
 
    [**DimType**](#DimType)
  Returns dimension type.
 
    [**DualValue**](#DualValue)
  Returns or sets dual value type of dimension value.
 
    [**Forshortened**](#Forshortened)
  Returns or sets foreshortened mode or not.
 
    [**HalfDimMode**](#HalfDimMode)
  Returns or sets half dimension mode or not.
 
    [**IsClipped**](#IsClipped)
  Returns the clipping status of the dimension.
 
    [**NbExtLine**](#NbExtLine)
  Returns numbers of extension line of dimension.
 
    [**NbSymb**](#NbSymb)
  Returns numbers of symbol of dimension.
 
    [**Parameters**](#Parameters)
  Returns the collection of parameters of the dimension.
 
    [**SymbolsSide**](#SymbolsSide)
  Returns or sets symbol side of dimension line.
 
    [**TrueDimMode**](#TrueDimMode)
  Returns or sets true dimension mode or not.
 
    [**ValueAngle**](#ValueAngle)
  Returns or sets angle of dimension value.
 
    [**ValueAutoMode**](#ValueAutoMode)
  Returns or sets auto mode of dimension value or not.
 
    [**ValueDisplay**](#ValueDisplay)
  Returns or sets display of dimension value state.
 
    [**ValueFrame**](#ValueFrame)
  Returns or sets frame type of dimension value.
 
    [**ValueInOut**](#ValueInOut)
  Returns or sets in/out mode of dimension value or not.
 
    [**ValueOrientation**](#ValueOrientation)
  Returns or sets orientation of dimension value.
 
    [**ValueReference**](#ValueReference)
  Returns or sets reference of dimension value.

 ## Method Index
 
    [**GetBoundaryBox**](#GetBoundaryBox)
  Get boundary box coordinates of dimension value.
 
    [**GetClip**](#GetClip)
  Gets informations of the dimension clipping.
 
    [**GetDimExtLine**](#GetDimExtLine)
  Returns the drawing extension line of the drawing dimension.
 
    [**GetDimLine**](#GetDimLine)
  Returns the drawing dimension line of the drawing dimension.
 
    [**GetTolerances**](#GetTolerances)
  Get tolerance infomation of dimension value.
 
    [**GetValue**](#GetValue)
  Returns the drawing value of the drawing dimension.
 
    [**MoveValue**](#MoveValue)
  Move dimension value.
 
    [**RestoreValuePosition**](#RestoreValuePosition)
  Restore dimension value position.
 
    [**SetClip**](#SetClip)
  Creates a clip on the dimension at the given point, with respect to the side given by iKeptSide.
 
    [**SetTolerances**](#SetTolerances)
  Set tolerance infomation of dimension value.
 
    [**Unclip**](#Unclip)
  Unclip the dimension if it is clipped.

 ## Properties   

 **Example:**
 
 This example retrieves cumulate mode or not MyDimension drawing dimension.


 **Example:**
 
 This example retrieves status of dimension MyDimension drawing dimension.


 **Example:**
 
 This example retrieves the dimension type MyDimension drawing dimension.


 **Example:**
 
 This example retrieves dual value type of dimension value MyDimension drawing dimension.


 **Example:**
 
 This example retrieves foreshortened mode or not MyDimension drawing dimension.


 **Example:**
 
 This example retrieves half dimension mode or not MyDimension drawing dimension.


 **Example:**
 
 This example gets clipping status of MyDimension path.


 **Example:**
 
 This example retrieves numbers of extension line of dimension MyDimension drawing dimension.


 **Example:**
 
 This example retrieves numbers of symbol of dimension MyDimension drawing dimension.


 **Example:**
 
 This example retrieves symbol side of dimension line MyDimension drawing dimension.


 **Example:**
 
 This example retrieves true dimension mode or not MyDimension drawing dimension.


 **Example:**
 
 This example retrieves angle of dimension value MyDimension drawing dimension.


 **Example:**
 
 This example retrieves auto mode of dimension value or not MyDimension drawing dimension.


 **Example:**
 
 This example retrieves display of dimension value state MyDimension drawing dimension.


 **Example:**
 
 This example retrieves frame type of dimension value MyDimension drawing dimension.


 **Example:**
 
 This example retrieves in/out mode of dimension value or not MyDimension drawing dimension.


 **Example:**
 
 This example retrieves orientation of dimension value MyDimension drawing dimension.


 **Example:**
 
 This example retrieves reference of dimension value MyDimension drawing dimension.


 ## Methods   

   **Parameters:**

     oValues
      List of boundary box coordinates (X1,Y1,X2,Y2,.....X4,Y4).
 
 **Example:**
 
 This example gets boundary box coordinates of MyDimension path.


   **Parameters:**

     oX
      X coordinate of position.
 
     oY
      Y coordinate of position.
 
     oKeptSide
       returns the part of the dimension line will be clipped.
 
 **Example:**
 

 **Example:**
 
 This example retrieves in DimExtLine 
 extension line of the MyDimension drawing dimension.


   **See also:** 

 **Example:**
 
 This example retrieves in DimDimLine 
 dimension line of the MyDimension drawing dimension.


   **See also:** 

   **Parameters:**

     oTolType
      Tolerance type
 
     oTolName
      Tolerance name
 
     oUpTol
      Upper tolerance value (alpha numerical type)
 
     oLowTol
      Lower tolerance value (alpha numerical type)
 
     odUpTol
      Upper tolerance value (numerical type)
 
     odLowTol
      Lower tolerance value (numerical type)
 
     oDisplayMode
      Tolerance display mode
 
 **Example:**
 
 This example gets tolerance infomation of MyDimension path.


 **Example:**
 
 This example retrieves in DimDimValue 
 value of the MyDimension drawing dimension.


   **See also:** 

   **Parameters:**

     X
      X coordinate of position.
 
     Y
      Y coordinate of position.
 
     SubPart
      Defines which part of the dimension should be moved.
     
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


 **Example:**
 
 This example gets Restore dimension value position of MyDimension path.


   **Parameters:**

     iX
      X coordinate of position.
 
     iY
      Y coordinate of position.
 
     iKeptSide
       Defines which part of the dimension should be kept.
 
 **Example:**
 
 This example clips dimension MyDimension path.


   **Parameters:**

     iTolType
      Tolerance type
 
     itolName
      Tolerance name
 
     iUpTol
      Upper tolerance value (alpha numerical type)
 
     iLowTol
      Lower tolerance value (alpha numerical type)
 
     idUpTol
      Upper tolerance value (numerical type)
 
     idLowTol
      Lower tolerance value (numerical type)
 
     DisplayMode
      Tolerance display mode
 
 **Example:**
 
 This example sets tolerance infomation of MyDimension path.


 **Example:**
 
 This example unclip MyDimension path.


---
