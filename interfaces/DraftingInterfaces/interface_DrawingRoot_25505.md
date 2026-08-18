# DrawingRoot (Object)

*** Represents the drawing object in drawing documents.***  

 **Warning**: This interface is not available with 2D Layout for 3D Design.---

 ## Property Index
 
    [**ActiveSheet**](#ActiveSheet)
  Retrieves or sets the active sheet of the drawing.
 
    [**Parameters**](#Parameters)
  Returns the collection of parameters of the drawing document.
 
    [**Relations**](#Relations)
  Returns the collection of relations of the drawing document.
 
    [**Sheets**](#Sheets)
  Returns the collection of drawing sheets of the drawing document.
 
    [**Standard**](#Standard)
  Returns or sets the drawing standard of the drawing document.

 ## Method Index
 
    [**Isolate**](#Isolate)
  Isolates all the drawing views of all the drawing sheets of the drawing document.
 
    [**Update**](#Update)
  Updates all the drawing sheets of the drawing document.
 
    [**reorder_Sheets**](#reorder_Sheets)
  Changes the positions of the sheets in this drawing according to the given 
 ordered list.

 ## Properties   

 **Example:**
 
 This example retrieves the active sheet in the drawing of the active document, supposed to be a drawing document.


 **Example:**
 
 This example retrieves in SheetCollection the collection of
 sheets currently managed by the active document, supposed to be a
 drawing document.


 **Example:**
 
 This example sets the drawing standard of the active document,
 supposed to be a drawing document, to ISO.


 ## Methods   

 **Example:**
 
 This example isolates all the drawing views of all the drawing sheets of the active document, supposed to be a drawing document.


 **Example:**
 
 This example updates the active document, supposed to be a drawing document.


 **Example:**
 
 This example inverts the sheet order of a drawing made of exactly two 
 regular sheets.


---
