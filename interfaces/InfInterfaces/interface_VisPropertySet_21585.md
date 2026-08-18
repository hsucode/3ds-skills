# VisPropertySet (Object)

*** Represents the graphic properties for the current selection.***  

 **Role**: We retrieve the graphic properties of the current selection 
 thanks to    

 ** The graphic properties are:**
 
 - *The Color*
   
The Color is defined by 3 components (red,green,blue). Each component ranges from 0 to 255
 - *The Opacity*
   
The opacity is defined from 255 (total opacity) to 0 (total transparency). 
 In Material visualization mode the transparency is real, so the element
 is truly  more or less opaque. But in another visualization mode, the transparency is a 
 simulation, so if the opacity is between 0 and 254 the element is transparent but with the same 
 visual effect and if the opacity is 255 the element is opaque.   
 - *The width of a line*
   
 Each index defines a width  customizable in Tools/Options.
 - *The type of a line*
   
Solid, Dashed, ...
 - *The symbol of a point*
   
Star, Dot, ...
 
 **A partial modification of an object**
   
A part (for example) contains faces, edges, lines, points. Interactively with the Edit 
 Properties command the end user can change their color, their line type and so one. To 
 go faster there is the Graphic Toolbar which contains a sub-set of properties.
 So this interface follows the behavior of the graphic toolbar. The color, the line type ...
 is applicated to the sub-element of the object defined by the application, and that you can
 retrieve in the graphic toolbar.   

 **A multiple selection**
   
When we modify a graphic property using the Setxxx methods, we modify 
 one by one each element of the current selection. 
   
When we read a graphic property using the Getxxx methods, we retrieve an information
 which is valid for all elements of the current selection.

 **Real versus Visible graphic properties**
   
Elements of the current selection are inside a specification tree:

 In this sample, product0 and Part1 are nodes and Part3 and Part2 are leaves.
   
Each element (node and leaf) of this tree has its own graphic properties: that is 
 the **"Real"** graphic properties.
 **But there is an inheritance mecanism, so each element has also "Visible"** 
 graphic properties. An element can be displayed with an another graphic properties that 
 its real graphic properties.
 **  
The inheritance is the following**: 
   
From the root of the tree, the first node with 
 an inheritance flag to 1, gives its property to each element below it. 
 For each graphic property there is an independantly inheritance. 

 In this sample the real colord of the product0 is red, blue for the part1, 
 green for the part3 and yellow for the part2. But the visible color of each element
 is red, because the product0 gives the red color at all the tree.

   **See also:** 

---

 ## Method Index
 
    [**GetLayer**](#GetLayer)
  Returns the layer for the current selection.
 
    [**GetPick**](#GetPick)
  Returns the state pick mode for the current selection.
 
    [**GetRealColor**](#GetRealColor)
  Retrieves the real color for the current selection.
 
    [**GetRealInheritance**](#GetRealInheritance)
  Retrieves the real inheritance flag for the current selection.
 
    [**GetRealLineType**](#GetRealLineType)
  Retrieves the real line type for the current selection.
 
    [**GetRealOpacity**](#GetRealOpacity)
  Retrieves the real opacity for the current selection.
 
    [**GetRealWidth**](#GetRealWidth)
  Retrieves the real line width for the current selection.
 
    [**GetShow**](#GetShow)
  Returns the state show mode for the current selection.
 
    [**GetSymbolType**](#GetSymbolType)
  Retrieves the symbol type for the current selection.
 
    [**GetVisibleColor**](#GetVisibleColor)
  Retrieves the displayed (visible) color for the current selection.
 
    [**GetVisibleInheritance**](#GetVisibleInheritance)
  Checks if the real property is hidden.
 
    [**GetVisibleLineType**](#GetVisibleLineType)
  Retrieves the displayed (visible) line type for the current selection.
 
    [**GetVisibleOpacity**](#GetVisibleOpacity)
  Retrieves the displayed (visible) opacity for the current selection.
 
    [**GetVisibleWidth**](#GetVisibleWidth)
  Retrieves the displayed (visible) line width for the current selection.
 
    [**SetLayer**](#SetLayer)
  Sets the layer for the current selection.
 
    [**SetPick**](#SetPick)
  Sets the state pick mode for the current selection.
 
    [**SetRealColor**](#SetRealColor)
  Sets the real color and the color inheritance flag for the current selection.
 
    [**SetRealLineType**](#SetRealLineType)
  Sets the real line type and the line type inheritance flag for the current selection.
 
    [**SetRealOpacity**](#SetRealOpacity)
  Sets the opacity and the opacity inheritance flag for the current selection.
 
    [**SetRealWidth**](#SetRealWidth)
  Sets the real line width and the line width inheritance flag for the current selection.
 
    [**SetShow**](#SetShow)
  Sets the state show mode for the current selection.
 
    [**SetSymbolType**](#SetSymbolType)
  Sets the symbol type.

 ## Methods   

   **Parameters:**

     oLayerType
     the type of the layer   

  When the type is equal to catVisLayerNone, the layer of the current selection is "none".   

  When the type is equal to catVisLayerBasic, the layer of the currection selection is indicated by the following parameter.   

     oLayerValue
     A value between 0 to 1000   

  This parameter is usefull only when the type of the layer is catVisLayerBasic.

   Example:  


   **Parameters:**

     oRed
     A value between 0 and 255
 
     oGreen
     A value between 0 and 255
 
     oBlue
     A value between 0 and 255
 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same real color, so 
 oRed, oGreen and oBlue are valid
 catVisPropertyUnDefined
 The real color is not the same for all elements of the current selection, so 
 oRed, oGreen and oBlue are not valid

   Example:  


   **Parameters:**

     iPropertyType
     The type of property: Color, Opacity, Line Width, Line Type 
 
     oInheritance
    
 0
 No heritance 
 1
 Heritance

     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same real inheritance flag 
 for the iPropertyType , so oInheritance is valid
 catVisPropertyUnDefined
 The real inheritance flag for iPropertyType is not the same for all elements of the current selection,
 so oInheritance is not valid

   Example:  


   **Parameters:**

     oLineType
    The value ranges from 1 to 63. Each indice is a line type customizable in
 the page Tools/Options/General/Display/Line Type.
 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same real line type , so 
 oLineType is valid
 catVisPropertyUnDefined
 The real line type is not the same for all elements of the current selection,
 so oLineType is not valid
 catVisProperty?
 At least one element of the current selection is not concerned by 
 this property, so oLineType is not valid

   Example:  


   **Parameters:**

     oOpacity
     a value between 0 (total transparency) and 255 (total opacity)
 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same real opacity value, so 
 oOpacity is valid
 catVisPropertyUnDefined
 The real opacity value is not the same for all elements of the current selection, so 
 oOpacity is not valid
 catVisProperty?
 At least one element of the current selection is not concerned by 
 this property, so oOpacity is not valid

   Example:  


   **Parameters:**

     oLineWidth
    The value ranges from 1 to 63. Each indice is a thickness customizable in
 the page Tools/Options/General/Display/thickness.
 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same real width , so 
 oLineWidth is valid
 catVisPropertyUnDefined
 The real width is not the same for all elements of the current selection,
 so oLineWidth is not valid
 catVisProperty?
 At least one element of the current selection is not concerned by 
 this property, so oLineWidth is not valid

   Example:  


   **Parameters:**

     oSymbolType
    The symbol type. See 

 to have values. 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same symbol type , so 
 oLineType is valid
 catVisPropertiesUnDefined
 The symbol type is not the same for all elements of the current selection,
 so oLineType is not valid
 catVisProperty?
 At least one element of the current selection is not concerned by 
 this property, so oSymbolType is not valid

   Example:  


   **Parameters:**

     oRed
     a value between 0 and 255
 
     oGreen
     a value between 0 and 255
 
     oBlue
     a value between 0 and 255
 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same visible color, so 
 oRed, oGreen and oBlue are valid
 catVisPropertyUnDefined
 The visible color is not the same for all elements of the current selection, so 
 oRed, oGreen and oBlue are not valid

   Example:  


   **Parameters:**

     iPropertyType
     The type of property : Color, Opacity, Line Width, Line Type 
 
     oInheritance
    
 0
 No heritance: All parents of each element of the current selection have an inheritance
 flag to 0.
 1
 Heritance: one parent of each element, perhaps the element itself, as a inheritance 
 flag to 1. 

     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same inheritance flag 
 for the iPropertyType , so oInheritance is valid
 catVisPropertyUnDefined
 The inheritance flag for iPropertyType is not the same for all elements of the current selection,
 so oInheritance is not valid

   **Parameters:**

     oLineType
    A value ranges from 1 to 63. 
 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same visible line type , so 
 oLineType is valid
 catVisPropertyUnDefined
 The visible line type is not the same for all elements of the current selection,
 so oLineType is not valid
 catVisProperty?
 At least one element of the current selection is not concerned by 
 this property, so oLineType is not valid

   Example:  


   **Parameters:**

     oOpacity
     a value between 0 (total transparency) and 255 (total opacity)
 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same visible opacity value, so 
 oOpacity is valid
 catVisPropertyUnDefined
 The visible opacity value is not the same for all elements of the current selection, so 
 oOpacity is not valid
 catVisProperty?
 At least one element of the current selection is not concerned by 
 this property, so oOpacity is not valid

   Example:  


   **Parameters:**

     oLineWidth
    A value ranges from 1 to 63. 
 
     oStatus
    **Legal value:**
 
 catVisPropertyDefined
 All elements in the current selection have the same visible width , so 
 oLineWidth is valid
 catVisPropertyUnDefined
 The visible width is not the same for all elements of the current selection,
 so oLineWidth is not valid
 catVisProperty?
 At least one element of the current selection is not concerned by 
 this property, so oLineWidth is not valid

   Example:  


   **Parameters:**

     iLayerType
     the type of the layer
 
     iLayerValue
     A value between 0 to 1000   

  This parameter is used only when the type of the layer is catVisLayerBasic.

   Example:  


   **Parameters:**

     iRed
     A value between 0 and 255
 
     iGreen
     A value between 0 and 255
 
     iBlue
     A value between 0 and 255
 
     iInheritance
    **Legal value:**
 
 0
 No heritance 
 1
 Heritance

   Example:  


   **Parameters:**

     iLineType
    The value ranges from 1 to 63. Each indice is a line type customizable in
 the page Tools/Options/General/Display/Line Type.
 
     iInheritance
    **Legal value:**
 
 0
 No heritance 
 1
 Heritance

   Example:  


   **Parameters:**

     iOpacity
     A value between 0 (total transparency) and 255 (total opacity). 
 
     iInheritance
    **Legal value:**
 
 0
 No heritance 

   Example:  


   **Parameters:**

     iLineWidth
    The value ranges from 1 to 63. Each indice is a thickness customizable in
 the page Tools/Options/General/Display/thickness.
 
     iInheritance
    **Legal value:**
 
 0
 No heritance 
 1
 Heritance

   Example:  


   **Parameters:**

     iSymbolType
   	The symbol type
	**legal values**:
	
	-  1 : a cross which looks like a "X".
	-  2 : a cross which looks like a "+"
	-  3 : an unfilled circle
	-  4 : two unfilled concentric circles
	-  5 : a filled circle
	-  6 : a filled square
	-  7 : a star which is the union of a 2D marker CROSS ,a 2D marker PLUS and a 2D marker DOT
	-  8 : a dot 
	-  9 : a smalldot (one pixel)
	 10 : a kind of arrow which points to the bottom-left

	
	 11 : a kind of arrow which points to the top-rigth

	
	-  FULLCIRCLE2 : a big 12
	-  FULLSQUARE2 : a big 13

   Example:  


---
