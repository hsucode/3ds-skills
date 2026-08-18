# DrawingWelding (Object)

***  Represents a drawing welding in a drawing view.***  

---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns or sets the angle of the drawing text.
 
    [**IdentificationLineSide**](#IdentificationLineSide)
  Returns or sets the welding identification line Side of the drawing welding symbol.
 
    [**Leaders**](#Leaders)
  Returns the drawing leader collection of the drawing welding.
 
    [**TextProperties**](#TextProperties)
  Returns the text properties of the drawing welding.
 
    [**WeldingSide**](#WeldingSide)
  Returns or sets the welding side of the drawing welding symbol.
 
    [**WeldingTail**](#WeldingTail)
  Returns or sets the welding tail of the drawing welding symbol.
 
    [**x**](#x)
  Returns or sets the x coordinate of the drawing welding.
 
    [**y**](#y)
  Returns or sets the y coordinate of the drawing welding.

 ## Method Index
 
    [**GetAdditionalSymbol**](#GetAdditionalSymbol)
  Returns the additional symbol of the drawing welding.
 
    [**GetFinishSymbol**](#GetFinishSymbol)
  Returns the finish symbol of the drawing welding.
 
    [**GetSymbol**](#GetSymbol)
  Returns the symbol of the drawing welding.
 
    [**GetTextRange**](#GetTextRange)
  Returns the field of the drawing welding in a drawing text range.
 
    [**SetAdditionalSymbol**](#SetAdditionalSymbol)
  Sets the additional symbol of the drawing welding.
 
    [**SetFinishSymbol**](#SetFinishSymbol)
  Sets the finish symbol of the drawing welding.
 
    [**SetSymbol**](#SetSymbol)
  Sets the symbol of the drawing welding.

 ## Properties   

 **Example:**
 
 This example sets the angle of the MyText drawing Text to 90
 degrees clockwise.
 You first need to compute the angle in degrees and set the
 minus sign to indicate the rotation is clockwise.


 **Example:**
 
 This example sets welding identification line Side to Up .


 **Example:**
 
 This example retrieves in LeaderCollection the collection of
 leaders of the MyWelding drawing welding.


 **Example:**
 
 This example retrieves in TextProperties the text properties of
 the MyWelding drawing welding..


 **Example:**
 
 This example sets welding side to Up .


 **Example:**
 
 This example displays the welding symbol tail.


 **Example:**
 
 This example retrieves in X the x coordinate of the 
 MyWelding drawing welding.


 **Example:**
 
 This example sets the y coordinate of the
 MyWelding drawing welding to 5 inches.
 You need first to convert the 5 inches into millmeters.


 ## Methods   

   **Parameters:**

     iWeld
      The xxx

 **Example:**
 
 This example sets an concave additinal symbol on the MyWelding drawing welding


   **Parameters:**

     iWeld
      The field on which finish symbol is applied.

 **Example:**
 
 This example returns the finish symbol on the first symbol of the MyWelding drawing welding


   **Parameters:**

     iWeld
      The field on which the symbol is applied
 
     oSymbol
      The welding symbol 

 **Example:**
 
 This example gets the symbol on the first field of the MyWelding drawing welding


   **Parameters:**

     iField
      The drawing welding field

   **Returns:** 
      The drawing text range that corresponds to the drawing welding field

 **Example:**
 
 This example retrieves the xxx. 


   **Parameters:**

     iSymbol
      The welding additional symbol
 
     iWeld
      The xxx

 **Example:**
 
 This example sets an concave additinal symbol on the MyWelding drawing welding


   **Parameters:**

     iFinishSymbol
      The finish welding symbol
 
     iWeld
      The field on which finish symbol will be applied.

 **Example:**
 
 This example sets the finish symbol on the first symbol of the MyWelding drawing welding


   **Parameters:**

     iSymbol
      The welding symbol
 
     iWeld
      The field on which the symbol is applied

 **Example:**
 
 This example sets a symbol on the first field of the MyWelding drawing welding


---
