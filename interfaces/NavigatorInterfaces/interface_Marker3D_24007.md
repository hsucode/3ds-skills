# Marker3D (Object)

***   Represents a marker 3D.***  

---

 ## Property Index
 
    [**Fill**](#Fill)
  Returns or sets the marker 3D's filling status (1 the figure is filled, 0 the figure is not filled).
 
    [**Frame**](#Frame)
  Returns or sets the marker 3D's framing status (1 the figure is framed, 0 the figure is not framed).
 
    [**Text**](#Text)
  Returns or sets the text for a text marker 3D.
 
    [**TextFont**](#TextFont)
  Returns or sets the text's font for a marker 3D.
 
    [**TextOrientation**](#TextOrientation)
  Returns or sets the orientation of text.
 
    [**TextSize**](#TextSize)
  Returns or sets the text's size for a marker 3D.
 
    [**Type**](#Type)
  Returns the type of the marker 3D.

 ## Method Index
 
    [**AddObject**](#AddObject)
  Adds a link to an object.
 
    [**CountObject**](#CountObject)
  Returns the number of objects which are linked to the marker 3D.
 
    [**GetObjectPositions**](#GetObjectPositions)
  Retrieves the coordinates of the anchor point of the marker on the object.
 
    [**GetTextPositions**](#GetTextPositions)
  Retrieves the coordinates of the positions of a text marker 3D.
 
    [**ItemObject**](#ItemObject)
  Returns an object which is linked to the marker 3D using its index.
 
    [**RemoveObject**](#RemoveObject)
  Removes an object which is linked to the marker 3D using its index.
 
    [**SetObjectPositions**](#SetObjectPositions)
  Sets the coordinates of the anchor point of the marker on the object.
 
    [**SetTextPositions**](#SetTextPositions)
  Sets the coordinates of the positions of a text marker 3D.
 
    [**Update**](#Update)
  Updates the the marker 3D: that is to take into account all modifications which occur since last update.

 ## Properties   

 ## Methods   

   **Parameters:**

     iObject
       The object to be linked.

   Example:  


   **Parameters:**

     iIndex
       The index of the object in the marker 3D.
    The index of the first object is 1, and
    the index of the last object is CountObject.
 
     oCoordinates
       The coordinates of the anchor point
    
    oCoordinates(0) is the X coordinate of the anchor point
    oCoordinates(1) is the Y coordinate of the anchor point
    oCoordinates(2) is the Z coordinate of the anchor point

   Example:  


   **Returns:** 
       The coordinates of the text anchor point
    
    oCoordinates(0) is the X coordinate of the text anchor point
    oCoordinates(1) is the Y coordinate of the text anchor point
    oCoordinates(2) is the Z coordinate of the text anchor point

   Example:  


   **Parameters:**

     iIndex
       The index of the object in the marker 3D.
    The index of the first object is 1, and
    the index of the last object is CountObject.

   **Returns:** 
       The retrieved object
 
   Example:  


   **Parameters:**

     iIndex
       The index of the object in the marker 3D.
    The index of the first object is 1, and
    the index of the last object is CountObject.

   Example:  


   **Parameters:**

     iIndex
       The index of the object in the marker 3D.
    The index of the first object is 1, and
    the index of the last object is CountObject.
 
     iCoordinates
       The coordinates of the anchor point
    
    oCoordinates(0) is the X coordinate of the anchor point
    oCoordinates(1) is the Y coordinate of the anchor point
    oCoordinates(2) is the Z coordinate of the anchor point

   Example:  


   **Parameters:**

     iCoordinates
       The coordinates of the text anchor point
    
    oCoordinates(0) is the X coordinate of the text anchor point
    oCoordinates(1) is the Y coordinate of the text anchor point
    oCoordinates(2) is the Z coordinate of the text anchor point

   Example:  
