# DrawingSheet (Object)

***  Represents a drawing sheet of the drawing document.***  

 The drawing sheet is included in a drawing document and contains
 drawing views.
 **Warning**: This interface is not available with 2D Layout for 3D Design.---

 ## Property Index
 
    [**GenViewsPosMode**](#GenViewsPosMode)
  Returns or sets the generative views position stability mode.
 
    [**Orientation**](#Orientation)
  Returns or sets the paper orientation.
 
    [**PageSetup**](#PageSetup)
  Returns the page setup.
 
    [**PaperSize**](#PaperSize)
  Returns or sets the paper size.
 
    [**PrintArea**](#PrintArea)
  Returns the print area definition object.
 
    [**ProjectionMethod**](#ProjectionMethod)
  Returns or sets the sheet projection mode .
 
    [**Scale**](#Scale)
  Returns or sets the scale of the drawing sheet.
 
    [**Scale2**](#Scale2)
  Returns or sets the scale of the drawing sheet (Workaround for VBA keyword).
 
    [**Views**](#Views)
  Returns the drawing view collection of the drawing sheet.

 ## Method Index
 
    [**Activate**](#Activate)
  Activates the drawing sheet.
 
    [**ForceUpdate**](#ForceUpdate)
  Forces the update of all the drawing views of the drawing sheet.
 
    [**GenerateDimensions**](#GenerateDimensions)
  Generates dimensions in all the drawing views of the drawing sheet.
 
    [**GetPaperHeight**](#GetPaperHeight)
  Gets the paper width of the drawing sheet.
 
    [**GetPaperWidth**](#GetPaperWidth)
  Gets the paper width of the drawing sheet.
 
    [**IsDetail**](#IsDetail)
  Checks whether the sheet is a detail sheet.
 
    [**Isolate**](#Isolate)
  Isolates the drawing sheet.
 
    [**PrintOut**](#PrintOut)
  Prints the drawing sheet according to its page setup on the default printer.
 
    [**PrintToFile**](#PrintToFile)
  Prints the drawing sheet according its page setup 
 in a file instead of being sent to a printer.
 
    [**SetAsDetail**](#SetAsDetail)
  Sets the sheet as a detail sheet.
 
    [**SetPaperHeight**](#SetPaperHeight)
  Sets the paper width of the drawing sheet, avalaible on user format.
 
    [**SetPaperWidth**](#SetPaperWidth)
  Sets the paper width of the drawing sheet, avalaible on user format.
 
    [**Update**](#Update)
  Updates the  drawing views of the drawing sheet.
 
    [**reorder_Views**](#reorder_Views)
  Changes the positions of the views in this sheet according to the given 
 ordered list.

 ## Properties   

 **Example:**
 
 This example sets the stability mode of the MySheet drawing sheet so that after an update,
 existing and unmodified geometries don't move globally.


 **Example:**
 
 This example sets the paper orientation for the MySheet
 drawing sheet to catPaperLandscape.


 **Example:**
 
 This example returns the page setup for the MySheet
 drawing sheet.


 **Example:**
 
 This example sets the page size for the MySheet
 drawing sheet to catPaperA4.


 **Example:**
 
 This example returns the print area for the MySheet
 drawing sheet.


 **Example:**
 
 This example sets the projection mode of the MySheet drawing sheet to catFirstAngle.


 **Example:**
 
 This example sets the scale of the MySheet drawing sheet to 0.5.


 **Example:**
 
 This example sets the scale of the MySheet drawing sheet to 0.5.


 **Example:**
 
 This example retrieves in ViewCollection the collection of
 views of the MySheet drawing sheet.


 ## Methods   

 **Example:**
 
 This example activates the MySheet drawing sheet.


 **Example:**
 
 This example forces the update of all the dawing views in the MySheet
 drawing sheet.


 **Example:**
 
 This example generates the dimensions for all the views in the MySheet
 drawing sheet.


   **Parameters:**

     oPaperHeight

 **Example:**
 
 This example get the height of the DrawingSheet1.


   **Parameters:**

     oPaperWidth

 **Example:**
 
 This example get the width of the DrawingSheet1.


 **Example:**
 
 This example checks whether MySheet is a detail sheet.


 **Example:**
 
 This example isolates the MySheet drawing sheet.


 **Example:**
 
 This example prints the DrawingSheet1 
 on the default printer.


   **Parameters:**

     fileName
      The full pathname of the file receiving the data.
 **Warning**: This method is not available with 2D Layout for 3D Design.

 **Example:**
 
 This example prints the DrawingSheet1 
 in a file.


 **Example:**
 
 This example changes the MySheet into a detail sheet.


   **Parameters:**

     iPaperHeight

 **Example:**
 
 This example set the height of the DrawingSheet1.


   **Parameters:**

     iPaperWidth

 **Example:**
 
 This example set the width of the DrawingSheet1.


 **Example:**
 
 This example updates the drawing views in the MySheet
 drawing sheet.


 **Example:**
  
 This example modifies the  views order of a sheet made of 
 a mainview, a backgroundview and two user-created views.
 (user-created views are inverted).


---
