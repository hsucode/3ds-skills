# Layout2DRoot (Object)

*** Interface to manage the 2D Layout root.***  

---

 ## Property Index
 
    [**ActiveSheet**](#ActiveSheet)
  Retrieves or sets the active sheet of the layout.
 
    [**Parameters**](#Parameters)
  Returns the collection of parameters of the layout.
 
    [**Relations**](#Relations)
  Returns the collection of relations of the part document.
 
    [**RenderingMode**](#RenderingMode)
  Set/Get the rendering mode of Layout2D.
 
    [**Sheets**](#Sheets)
  Returns the collection of Layout2D sheets of the part document.
 
    [**Standard**](#Standard)
  Returns or sets the DrawingStandard of the part document.
 
    [**VisuIn3D**](#VisuIn3D)
  Set/Get the 3D visualization mode of the layout in the 3D Viewer
 ie in the 3D windows and in the background of each view in every 2D context.

 ## Method Index
 
    [**reorder_Sheets**](#reorder_Sheets)
  Changes the positions of the sheets in this drawing according to the given 
 ordered list.

 ## Properties   

 **Example:**
 
 This example retrieves the active sheet 
 currently managed by the layout root of a part of the active document, 
 supposed to be a part document.


 **Example:**
 
 This example sets the rendering mode to catRenderShadingWithEdges for the layout root of a part of the active document.


 **Example:**
 
 This example retrieves in SheetCollection the collection of
 sheets currently managed by the layout root of a part of the active document, 
 supposed to be a part document.


 **Example:**
 
 This example sets the drawing standard 
 currently managed by the layout root of a part of the active document, 
 supposed to be a part document, to ISO.


   **See also:** 

 ## Methods   

 **Example:**
 
 This example inverts the sheet order of a drawing made of exactly two 
 regular sheets.


---
