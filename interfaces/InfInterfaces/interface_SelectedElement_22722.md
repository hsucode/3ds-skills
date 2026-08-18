# SelectedElement (Object)

*** Represents an element contained by a Selection object.***  

 This object is an object contained by a  object. The 
 object contains 
 objects, which are accessed through the 
 and 
 methods.
---

 ## Property Index
 
    [**Document**](#Document)
  Returns the document to which the selected element belongs.
 
    [**LeafProduct**](#LeafProduct)
  Returns the leaf product corresponding to the selection in the specification tree.
 
    [**Reference**](#Reference)
  Returns a Reference version of the Value property.
 
    [**Type**](#Type)
  Returns the string constant which describes the selected element Automation type.
 
    [**Value**](#Value)
  Returns the actual selected automation object.

 ## Method Index
 
    [**GetCoordinates**](#GetCoordinates)
  Returns the coordinates of the pick point.

 ## Properties   

 ## Methods   

   **Parameters:**

     oPoint
    The coordinates of the pick point, i.e. the hit between the geometric object and the cursor. 
 The length of this parameter will be 3, except if the document is a 

   Example:  


---
