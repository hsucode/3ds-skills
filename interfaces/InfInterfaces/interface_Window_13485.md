# Window (Object)

*** Represents the window.***  

 The window is the object that accommodates one or several viewers
 to display your objects,
 and which makes the link with the windowing system.---

 ## Property Index
 
    [**ActiveViewer**](#ActiveViewer)
  Returns the active viewer in the window.
 
    [**Caption**](#Caption)
  Returns or sets the window caption.
 
    [**Height**](#Height)
  Returns or sets the window height.
 
    [**Left**](#Left)
  Returns or sets the distance of the window with respect to the inner
 left side of the frame.
 
    [**PageSetup**](#PageSetup)
  Returns or sets the page setup of the window.
 
    [**Top**](#Top)
  Returns or sets the distance of the window with respect to the inner
 top side of the frame.
 
    [**Viewers**](#Viewers)
  Returns the collection of viewers attached to the window.
 
    [**Width**](#Width)
  Returns or sets the window width.
 
    [**WindowState**](#WindowState)
  Returns or sets the window state.

 ## Method Index
 
    [**Activate**](#Activate)
  Activates a window.
 
    [**ActivateNext**](#ActivateNext)
  Activates the window following the current active one in the window
 collection.
 
    [**ActivatePrevious**](#ActivatePrevious)
  Activates the window preceding the current active one in the window
 collection.
 
    [**Close**](#Close)
  Closes the window.
 
    [**NewWindow**](#NewWindow)
  Creates a new window.
 
    [**PrintOut**](#PrintOut)
  Prints the active viewer of the window according to the window's
 page setup on the default printer.
 
    [**PrintToFile**](#PrintToFile)
  Prints the active viewer of the window according to the window's
 page setup in a file instead of being sent to a printer.

 ## Properties   

 **Example:**
 
 This example retrieves the active viewer in the
 CADWindow window in ViewerToWorkIn.


 **Example:**
 
 This example sets the window caption for the CADWindow
 window to: CAD 3D Window.


 **Example:**
 
 This example sets the window height for the CADWindow
 window to 300 pixels.


 **Example:**
 
 This example sets the distance of the window with respect to the inner
 left side of the frame for the CADWindow window to 150 pixels.


 **Example:**
 
 This example sets the page setup for the CADWindow window to
 an existing page setup for the A4 paper size A4PageSetup.


 **Example:**
 
 This example sets the distance of the window with respect to the inner
 top side of the frame for the CADWindow window to 50 pixels.


 **Example:**
 
 This example retrieves the collection of viewers attached to the
 CADWindow window in ViewerCollection.


 **Example:**
 
 This example sets the window width for the CADWindow
 window to 450 pixels.


 **Example:**
 
 This example sets the window state for the CADWindow
 window to catWindowStateMaximized.


 ## Methods   

 **Example:**
 
 This example activates the CADWindow window.


 **Example:**
 
 This example activates the window following the current CADWindow 
 window in the window collection.


 **Example:**
 
 This example activates the window preceding the current CADWindow
 window in the window collection.


 **Example:**
 
 This example closes the CADWindow window.


 **Example:**
 
 This example creates a new window named CADNewWindow from
 the CADWindow window.


 **Example:**
 
 This example prints the CADWindow window's active viewer
 on the default printer.


   **Parameters:**

     fileName
      The full pathname of the file receiving the data.

 **Example:**
 
 This example prints the CADWindow window's active viewer
 in a file.


---
