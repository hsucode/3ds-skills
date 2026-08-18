# Viewer (Object)

*** Represents the viewer.***  

 The viewer is the object that makes your objects display on the screen.---

 ## Property Index
 
    [**FullScreen**](#FullScreen)
  Returns or sets the state of a viewer to occupy the whole screen.
 
    [**Height**](#Height)
  Returns the viewer's height, in pixels.
 
    [**Width**](#Width)
  Returns the viewer's width, in pixels.

 ## Method Index
 
    [**Activate**](#Activate)
  Activates the viewer in the window.
 
    [**CaptureToFile**](#CaptureToFile)
  Captures the actually displayed scene by the viewer as an image,
 and stores the image in a file.
 
    [**GetBackgroundColor**](#GetBackgroundColor)
  Gets the viewer's background color.
 
    [**NewCamera**](#NewCamera)
  Creates a new camera from the viewpoint of the viewer.
 
    [**PutBackgroundColor**](#PutBackgroundColor)
  Sets the viewer's background color.
 
    [**Reframe**](#Reframe)
  Reframes the viewer's contents (Fits all in).
 
    [**Update**](#Update)
  Updates the viewer's contents.
 
    [**ZoomIn**](#ZoomIn)
  Zooms in the viewer's contents.
 
    [**ZoomOut**](#ZoomOut)
  Zooms out the viewer's contents.

 ## Properties   

 **True** if the viewer occupies the whole screen.

 **Example:**
 
 This example retrieves in IsFullScreen whether the
 MyViewer viewer occupies the whole screen.


 **Example:**
 
 This example retrieves the height of the MyViewer viewer. 


 **Example:**
 
 This example retrieves the width of the MyViewer viewer.


 ## Methods   

 **Example:**
 
 This example activates Viewers(1) in the window MyWindow.


   **Parameters:**

     iFormat
      The format in which the image will be created
 
     iFile
      The full pathname of the file into which you want to store the
   captured image
 
 **Example:**
 
 This example captures the displayed part of the
 MyViewer viewer as a BMP image, and stores it in the
 e:\MyImage.bmp file.


 **Example:**
 
 This example gets the background color of the MyViewer viewer.


 **Example:**
 
 This example creates the MyCamera new camera by using the
 current viewpoint of the MyViewer viewer.


 **Example:**
 
 This example sets the background color of the MyViewer viewer 
 to blue, that is the color with (0.,0.,1.) coordinates


 **Example:**
 
 This example reframes the contents of the MyViewer viewer.


 **Example:**
 
 This example updates the contents of the MyViewer viewer.


 **Example:**
 
 This example zooms in the contents of the MyViewer viewer.


 **Example:**
 
 This example zooms out the contents of the MyViewer viewer.


---
