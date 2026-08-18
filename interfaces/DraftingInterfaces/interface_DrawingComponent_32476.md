# DrawingComponent (Object)

***   Represents a drawing component instance (ditto) in a drawing view.***  

---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns or sets the angle of the drawing component instance.
 
    [**CompRef**](#CompRef)
  Returns the component reference of this drawing component instance.
 
    [**Scale2**](#Scale2)
  Returns or sets the scale of the drawing component instance (Workaround for VBA keyword).
 
    [**x**](#x)
  Returns or sets the x coordinate of the drawing component instance position.
 
    [**y**](#y)
  Returns or sets the y coordinate of the drawing component instance position.

 ## Method Index
 
    [**Explode**](#Explode)
  Explodes the drawing component instance (every sub elements of the drawing component
 are created).
 
    [**ExplodeAndSelect**](#ExplodeAndSelect)
  Explodes the drawing component instance (every sub elements of the drawing component
 are created) and put created sub elements in selection set.
 
    [**ExposeCompRef**](#ExposeCompRef)
  Exposes the component reference of this drawing component instance in a new detail sheet.
 
    [**ExposeCompRefInSheet**](#ExposeCompRefInSheet)
  Exposes the component reference of this drawing component instance in a specific detail sheet.
 
    [**Flip**](#Flip)
  Flips the drawing component instance around X axis
 To flip around Y axis you have to flip the component around X and to add
 a rotation of 180 degrees.
 
    [**GetFlip**](#GetFlip)
  Returns the flip state of a drawing component instance around X axis.
 
    [**GetMatrix**](#GetMatrix)
  Gets the matrix of the drawing component instance.
 
    [**GetModifiableObject**](#GetModifiableObject)
  Gets a modifiable object by index or name in this drawing component instance.
 
    [**GetModifiableObjectsCount**](#GetModifiableObjectsCount)
  Gets the number of modifiable objects in this drawing component instance.
 
    [**SetMatrix**](#SetMatrix)
  Sets the matrix of the drawing component instance.

 ## Properties   

 **Example:**
 
 This example sets the angle of the MyComponent drawing component instance to 90
 degrees clockwise.
 You first need to compute the angle in radians and set the
 minus sign to indicate the rotation is clockwise.


 **Example:**
 
 This example gets the drawing component reference of the
 MyComponent drawing component instance.


 **Example:**
 
 This example sets the scale of the MyComponent drawing component instance to 0.5.


 **Example:**
 
 This example sets the x coordinate of the position of the
 MyComponent drawing component instance to 5 inches.
 You need first to convert the 5 inches into millimeters.


 **Example:**
 
 This example sets the y coordinate of the position of the
 MyComponent drawing component instance to 5 inches.
 You need first to convert the 5 inches into millimeters.


 ## Methods   

 **Example:**
 
 This example Explodes the MyComponent drawing component instance and removes it.


 **Example:**
 
 This example Explodes the MyComponent drawing component instance.


 **Example:**
 
 This example exposes the component reference of the MyComponent drawing
 component instance in a new detail sheet.


   **Parameters:**

     iSheet
    The drawing sheet where the reference component has to be exposed.
 This sheet has to be a detail sheet, if not the component reference
 will be placed in a new detail sheet.

 **Example:**
 
 This example exposes the component reference of the MyComponent drawing
 component instance in the MyDetailSheet drawing sheet.


 **Example:**
 
 This example Flips the MyComponent drawing component instance.


 **Example:**
 
 This example Get the flip info of the MyComponent drawing component instance.


   **Parameters:**

     ioMatrix[0]
    The 1st coordinate of the first vector
 
     ioMatrix[1]
    The 2nd coordinate of the first vector
 
     ioMatrix[2]
    The 1st coordinate of the second vector
 
     ioMatrix[3]
    The 2nd coordinate of the second vector
 
     ioMatrix[4]
    The x value of the translation vector
 
     ioMatrix[5]
    The y value of the translation vector

 **Example:**
 
 This example Gets the first modifiable object in the MyComponent drawing 
 component instance.


 **Example:**
 
 This example Gets the number of modifiable objects in MyComponent drawing 
 component instance.


   **Parameters:**

     ioMatrix[0]
    The 1st coordinate of the first vector
 
     ioMatrix[1]
    The 2nd coordinate of the first vector
 
     ioMatrix[2]
    The 1st coordinate of the second vector
 
     ioMatrix[3]
    The 2nd coordinate of the second vector
 
     ioMatrix[4]
    The x value of the translation vector
 
     ioMatrix[5]
    The y value of the translation vector

---
