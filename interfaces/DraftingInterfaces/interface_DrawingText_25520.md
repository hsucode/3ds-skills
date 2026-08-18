# DrawingText (Object)

***  Represents a drawing text in a drawing view.***  

---

 ## Property Index
 
    [**AnchorPosition**](#AnchorPosition)
  Returns or sets the anchor position of the drawing text.
 
    [**Angle**](#Angle)
  Returns or sets the angle of the drawing text.
 
    [**AssociativeElement**](#AssociativeElement)
  Returns or sets the associative object of the drawing text.
 
    [**FrameType**](#FrameType)
  Returns or sets the frame type of the drawing text.
 
    [**Leaders**](#Leaders)
  Returns the drawing leader collection of the drawing text.
 
    [**Text**](#Text)
  Returns or sets character string that makes up the text.
 
    [**TextProperties**](#TextProperties)
  Returns the text properties of the drawing text.
 
    [**WrappingWidth**](#WrappingWidth)
  Returns or sets the wrapping width of the drawing text.
 
    [**x**](#x)
  Returns or sets the x coordinate of the text.
 
    [**y**](#y)
  Returns or sets the y coordinate of the text.

 ## Method Index
 
    [**ActivateFrame**](#ActivateFrame)
  Activates the text frame of the drawing text.
 
    [**GetFontName**](#GetFontName)
  Returns the font name on a substring of the drawing text.
 
    [**GetFontSize**](#GetFontSize)
  Returns the font size on a substring of the drawing text.
 
    [**GetModifiableIn2DComponentInstances**](#GetModifiableIn2DComponentInstances)
  Returns if the text is modifiable or not in 2D component instances.
 
    [**GetParameterOnSubString**](#GetParameterOnSubString)
  Returns a property on a substring of the drawing text.
 
    [**InsertVariable**](#InsertVariable)
  Sets a Parameter in a string of the drawing text.
 
    [**SetFontName**](#SetFontName)
  Sets the font size on a substring of the drawing text.
 
    [**SetFontSize**](#SetFontSize)
  Sets the font size on a substring of the drawing text.
 
    [**SetModifiableIn2DComponentInstances**](#SetModifiableIn2DComponentInstances)
  Sets the text as modifiable in 2D component instances.
 
    [**SetParameterOnSubString**](#SetParameterOnSubString)
  Sets a property on a substring of the drawing text.

 ## Properties   

 **Example:**
 
 This example sets the anchor position of the MyText drawing text to 
 top left position.


 **Example:**
 
 This example sets the angle of the MyText drawing Text to 90
 degrees clockwise.
 You first need to compute the angle in degrees and set the
 minus sign to indicate the rotation is clockwise.


 **Example:**
 
 This example sets an associative line of the MyText drawing text to 
 top left position. 


 **Example:**
 
 This example sets the frame type of the MyText drawing text to 
 an ellipse.


 **Example:**
 
 This example retrieves in LeaderCollection the collection of
 leaders of the MyText drawing text.


 **Example:**
 
 This example retrieves in CharString the character string of the 
 MyText drawing text.


 **Example:**
 
 This example retrieves in TextProperties the text properties of
 the MyText drawing text.


 **Example:**
 
 This example sets the wrapping width of the MyText drawing text to 50.


 **Example:**
 
 This example retrieves the x coordinate of the text 
 MyText drawing text.


 **Example:**
 
 This example sets the y coordinate of the text
 MyText drawing text to 5 inches.
 You need first to convert the 5 inches into meters.


 ## Methods   

 **Example:**
 
 This example adds a rectangle frame to MyText drawing text.

 This example removes the frame to MyText drawing text.


   **Parameters:**

     iFirst
      The first character to which the property should apply 
 
     inbCharacter
      The number of characters to which the property should apply

   **Returns:** 
    oFontName    The name of the font
 
 **Example:**
 
 This example gets the MyText drawing text font.


   **Parameters:**

     iFirst
      The first character to which the property should apply 
 
     inbCharacter
      The number of characters to which the property should apply

   **Returns:** 
    oFontSize    The size of the font
 
 **Example:**
 
 This example gets the MyText font size.


 **Example:**
 
 This example retrieves if MyText drawing text is modifiable or not


   **Parameters:**

     iParam
      The drawing text property
 
     iFirst
      The first character to which the property should apply 
 
     inbCharacter
      The number of characters to which the property should apply

   **Returns:** 
    oval   The value corresponding to the property

 **Example:**
 
 This example gets the parameter Italic on MyText drawing text.


   **Parameters:**

     iFirst
      The first character from which the parameter is inserted 
 
     inbCharacter
      The number of characters the parameter will replace
 
     iParameter
      The parameter to be inserted
 
 **Example:**
 
 This example sets a parameter right at the end of MyText drawing text.


   **Parameters:**

     iFirst
      The first character to which the property should apply 
 
     inbCharacter
      The number of characters to which the property should apply
 
     iFontName
       The name of the font

 **Example:**
 
 This example sets the MyText drawing text font as Courrier 10 BT.


   **Parameters:**

     iFirst
      The first character to which the property should apply 
 
     inbCharacter
      The number of characters to which the property should apply
 
     iFontSize
       The size of the font
 
 **Example:**
 
 This example sets the MyText font size to 3.5.


 **Example:**
 
 This example sets the MyText drawing text as modifiable.


   **Parameters:**

     iParam
      The drawing text property
 
     iFirst
      The first character to which the property should apply 
 
     inbCharacter
      The number of characters to which the property should apply
 
     iVal
       The value to be applied according to the property
 
 **Example:**
 
 This example sets all MyText drawing text in bold character.


---
