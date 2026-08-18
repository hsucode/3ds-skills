# DrawingTextProperties (Object)

***  Represents the properties of a drawing text in a drawing view.***  

 This interface is obtained from CATIADrawingText or CATIADrawingWelding interface.
 Update method must be called after text properties modification to refresh the visualization.---

 ## Property Index
 
    [**AnchorPoint**](#AnchorPoint)
  Returns or sets the anchor point of the drawing text.
 
    [**Blanking**](#Blanking)
  Returns or sets the blanking mode of the drawing text.
 
    [**Bold**](#Bold)
  Returns or sets the drawing text font bold property.
 
    [**Color**](#Color)
  Returns or sets the color of the drawing text.
 
    [**FontName**](#FontName)
  Returns or sets the font name of the  drawing text.
 
    [**FontSize**](#FontSize)
  Returns or sets the font size of the  drawing text.
 
    [**FrameType**](#FrameType)
  Returns or sets the frame type of the drawing text.
 
    [**Italic**](#Italic)
  Returns or sets the drawing text font italic property.
 
    [**Justification**](#Justification)
  Returns or sets the drawing text font justification property.
 
    [**Kerning**](#Kerning)
  Font kerning property.
 
    [**Mirror**](#Mirror)
  Returns or sets the mirroring of the drawing text.
 
    [**Overline**](#Overline)
  Returns or sets the drawing text font overline property.
 
    [**StrikeThru**](#StrikeThru)
  Returns or sets the drawing text font strikethrough property.
 
    [**Subscript**](#Subscript)
  Returns or sets the drawing text font subscript property.
 
    [**Superscript**](#Superscript)
  Returns or sets the drawing text font superscript property.
 
    [**Underline**](#Underline)
  Returns or sets the drawing text font underline property.

 ## Method Index
 
    [**ActivateFrame**](#ActivateFrame)
  Activates the text frame of the drawing text.
 
    [**Update**](#Update)
  Update the properties of the drawing text.

 ## Properties   

 **Example:**
 
 This example sets the AnchorPoint of the MyText drawing text to 
 the right


 **Example:**
 
 This example sets the blanking mode type of MyText drawing text to active on geom


 **True** if the drawing text is bold formatted. 

 **Example:**
 
 This example get the parameter bold on MyText drawing text.


 **Example:**
 
 This example sets the Color type of the MyText drawing text to red


 **Example:**
 
 This example sets the MyText drawing text font as Courrier 10 BT.


 **Example:**
 
 This example sets the MyText drawing text font size to 3.5.


 **Example:**
 
 This example sets the frame type of the MyText drawing text to 
 an ellipse


 **True** if the drawing text is formatted as italic. 

 **Example:**
 
 This example set the parameter Italic on MyText drawing text.


 **True** if the drawing text font is justified.

 **Example:**
 
 This example sets the Justification type of the MyText drawing text to 
 the right


 **True** if the drawing text font is formatted as kerning

 **Example:**
 
 This example set the parameter kerning on MyText drawing text.


 **Example:**
 
 This example sets the Mirror type of the MyText drawing text to no flip


 **True** if the drawing text is overlined. 

 **Example:**
 
 This example get the parameter Overline on MyText drawing text.


 **True** if the drawing text font is striked through. 

 **Example:**
 
 This example set the parameter StrikeThru on MyText drawing text.


 **True** if the drawing text font is formatted as subscript.

 **Example:**
 
 This example set the parameter Subscript on MyText drawing text.


 **True** if the drawing text font is formatted as superscript. 

 **Example:**
 
 This example set the parameter Superscript on MyText drawing text.


 **True** if the drawing text is underlined. 

 **Example:**
 
 This example get the parameter bold on MyText drawing text.


 ## Methods   

   **Parameters:**

     iType
      The text frame type

 **Example:**
 
 This example add a rectangle frame to MyText drawing text.


   Example:  


 **Example:**
 
 This example update the properties to MyText drawing text.


---
