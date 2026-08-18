# Marker2D (Object)

***   Represents a marker 2D in a specified annotated view.***  

---

 ## Property Index
 
    [**Fill**](#Fill)
  Returns or sets the Marker2D's filling status (1 the figure is filled, 0 the figure is not filled).
 
    [**Frame**](#Frame)
  Returns or sets the Marker2D's framing status (1 the figure is framed, 0 the figure is not framed).
 
    [**Picture**](#Picture)
  Returns or sets the path to a picture file for a picture Marker2D.
 
    [**Text**](#Text)
  Returns or sets the text for a text Marker2D.
 
    [**TextAngle**](#TextAngle)
  Returns or sets the text's angle for a text Marker2D.
 
    [**TextFont**](#TextFont)
  Returns or sets the text's font for a text Marker2D.
 
    [**TextOrientation**](#TextOrientation)
  Return or set the orientation of text.
 
    [**TextSize**](#TextSize)
  Returns or sets the text's size for a text Marker2D.
 
    [**Type**](#Type)
  Returns the type of the marker 2D.

 ## Method Index
 
    [**GetPositions**](#GetPositions)
  Retrieves the coordinates of the positions of the Marker2D.
 
    [**SetPositions**](#SetPositions)
  Sets the coordinates of the positions of the Marker2D.

 ## Properties   

 ## Methods   

   **Parameters:**

     oCoordinates
       The coordinates of the positions expressed as an array of variants are:
    
    oCoordinates(0) is the X coordinate of the first point
    oCoordinates(1) is the Y coordinate of the first point
    oCoordinates(2) is the X coordinate of the second point
    oCoordinates(3) is the Y coordinate of the second point
    oCoordinates(n*2-2) is the X coordinate of the n-th point
    oCoordinates(n*2-1) is the Y coordinate of the n-th point

   Example:  


   **Parameters:**

     iCoordinates
       The coordinates of the positions expressed as an array of variants are:
    
    iCoordinates(0) is the X coordinate of the first point
    iCoordinates(1) is the Y coordinate of the first point
    iCoordinates(2) is the X coordinate of the second point
    iCoordinates(3) is the Y coordinate of the second point
    oCoordinates(n*2-2) is the X coordinate of the n-th point
    oCoordinates(n*2-1) is the Y coordinate of the n-th point

   Example:  


---
