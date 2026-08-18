# Layout2DSheet (Object)

*** The interface to access a Layout2D Sheet.***  

---

 ## Property Index
 
    [**Orientation**](#Orientation)
  Returns or sets the paper orientation.
 
    [**PageSetup**](#PageSetup)
  Returns the page setup.
 
    [**PaperHeight**](#PaperHeight)
  Gets or Sets the paper width of the layout sheet.
 
    [**PaperName**](#PaperName)
  Returns or sets the paper format name.
 
    [**PaperSize**](#PaperSize)
  Returns or sets the paper size.
 
    [**PaperWidth**](#PaperWidth)
  Gets or Sets the paper width of the layout sheet.
 
    [**PrintArea**](#PrintArea)
  Returns the print area definition object.
 
    [**ProjectionMethod**](#ProjectionMethod)
  Returns or sets the sheet projection mode .
 
    [**SheetScale**](#SheetScale)
  Returns or sets the scale of the Layout2D sheet.
 
    [**Views**](#Views)
  Returns the Layout2D view collection of the Layout2D sheet.
 
    [**VisuIn3D**](#VisuIn3D)
  Set/Get the 3D visualization mode of the sheet in the 3D Viewer
 ie in the 3D windows and in the background of each view in every 2D context.

 ## Method Index
 
    [**Activate**](#Activate)
  Activates the Layout2D sheet.
 
    [**IsDetail**](#IsDetail)
  Checks whether the sheet is a detail sheet.
 
    [**PrintOut**](#PrintOut)
  Prints the Layout2D sheet according to its page setup on the default printer.
 
    [**PrintOut2**](#PrintOut2)
  Prints the Layout2D sheet according to its page setup on the default printer.
 
    [**PrintToFile**](#PrintToFile)
  Prints the Layout2D sheet according its page setup 
 in a file instead of being sent to a printer.
 
    [**PrintToFile2**](#PrintToFile2)
  Prints the Layout2D sheet according its page setup 
 in a file instead of being sent to a printer.
 
    [**reorder_Views**](#reorder_Views)
  Changes the positions of the views in this sheet according to the given 
 ordered list.

 ## Properties   

 **Example:**
 
 This example sets the paper orientation for the MySheet
 Layout2D sheet to catPaperLandscape.


 **Example:**
 
 This example returns the page setup for the MySheet
 Layout2D sheet.


   **Parameters:**

     oPaperHeight

 **Example:**
 
 This example get the height of the Layout2DSheet1.


 **Example:**
 
 This example sets the paper format name for the MySheet
 Layout2D sheet to DSFormat1.


 **Example:**
 
 This example sets the page size for the MySheet
 Layout2D sheet to catPaperA4.


   **Parameters:**

     oPaperWidth

 **Example:**
 
 This example get the width of the Sheet1.


 **Example:**
 
 This example returns the print area for the MySheet
 Layout2D sheet 2DL.


 **Example:**
 
 This example sets the projection mode of the MySheet Layout2D sheet to catFirstAngle.


 **Example:**
 
 This example sets the scale of the MySheet Layout2D sheet to 0.5.


 **Example:**
 
 This example retrieves in ViewCollection the collection of
 views 2DL of the MySheet Layout2D sheet.


   **See also:** 

 ## Methods   

 **Example:**
 
 This example activates the MySheet layout2dsheet.


 **Example:**
 
 This example checks whether MySheet is a detail sheet.


   **Parameters:**

     iRenderingMode
      The rendering mode to use for the backgrounds of the views in the sheet.

 **Example:**
 
 This example prints the Layout2DSheet1 
 on the default printer.


 **Example:**
 
 This example prints the Layout2DSheet1 
 on the default printer.


   **Parameters:**

     fileName
      The full pathname of the file receiving the data.
 
     iRenderingMode
      The rendering mode to use for the backgrounds of the views in the sheet.

 **Example:**
 
 This example prints the Layout2DSheet1 
 in a file.


   **Parameters:**

     fileName
    The full pathname of the file receiving the data.

 **Example:**
 
 This example prints the Layout2DSheet1 
 in a file.


 **Example:**
  
 This example modifies the  views order of a sheet made of 
 a mainview, a backgroundview and two user-created views.
 (user-created views are inverted).


---
