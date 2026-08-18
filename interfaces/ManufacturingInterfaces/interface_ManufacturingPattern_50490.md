# ManufacturingPattern (Object)

 The Manufacturing Pattern is a specialized feature used to machine the same item 
 several times at several positions.  

---

 ## Property Index
 
    [**ToolAxisStrategy**](#ToolAxisStrategy)
  Returns or sets the Tool Axis Strategy of a Manufacturing Pattern.

 ## Method Index
 
    [**ActivatePoint**](#ActivatePoint)
  Activates a point of a Manufacturing Pattern.
 
    [**AddPartSurface**](#AddPartSurface)
  Adds a Part Surface to the Manufacturing Pattern.
 
    [**AddPosition**](#AddPosition)
  Adds a position to the Manufacturing Pattern.
 
    [**DeactivatePoint**](#DeactivatePoint)
  Deactivates a point of a Manufacturing Pattern.
 
    [**GetAnAttribute**](#GetAnAttribute)
  Retreive the attribute of Manufacturing Pattern from its name.
 
    [**GetLocalToolAxis**](#GetLocalToolAxis)
  Retrieve the local tool axis of a point of a Manufacturing Pattern.
 
    [**GetNumbers**](#GetNumbers)
  Retrieve the number of the points of a Manufacturing Pattern.
 
    [**RemovePartSurfaces**](#RemovePartSurfaces)
  Remove the Part Surfaces of the Manufacturing Pattern.
 
    [**Reverse**](#Reverse)
  Reverses the numbering of a Manufacturing Pattern.
 
    [**SetItemToCopy**](#SetItemToCopy)
  Sets the feature to be copied.
 
    [**SetLocalToolAxis**](#SetLocalToolAxis)
  Sets a local tool axis to a point of a Manufacturing Pattern.
 
    [**StartPoint**](#StartPoint)
  Sets a point of a Manufacturing Pattern as the start point.

 ## Properties   

 **Examples:**
 The following example returns the Tool Axis Strategy ThisToolAxisStrategy
 of the manufacturing pattern CurrentMfgPattern

 The next example sets the Tool Axis Strategy of the manufacturing pattern CurrentMfgPattern


 ## Methods   

   **Parameters:**

     iPointNumber
      The number of the point to activate.
 
 **Example:**
 The following example activates the point number 2 of the
 manufacturing pattern mfgPattern:


   **Parameters:**

     iPartSurface
      The part surface to be added.
 
     iProduct
      The product containing the part surface to add. 
 
     iNotify
      The flag to specify if a refresh of the visualization is needed.
   Usually, this parameter is set to 1. In the case of a loop, it should be set to 1
   only on the last call of the method. 
   **Legal values**: The parameter can be
   
     0      no notification is sent
     1      a notification is sent

 **Example:**
 The following example adds the part surface 'TopPlane' to the
 manufacturing pattern mfgPattern:


   **Parameters:**

     iPosition
      The position to be added.
   **Legal values**: The position can be a
   
     Design Hole      the point is the origin point of the hole   
     Design Pattern   points are retrieved from the design pattern  
     Point            the point coordinates are retrieved from the added point
     Circle           the point is the center of the circle   

     iProduct
      The product containing the position to add. 
 
     iNotify
      The flag to specify if a refresh of the visualization is needed.
   Usually, this parameter is set to 1. In the case of a loop, it should be set to 1
   only on the last call of the method. 
   **Legal values**: The parameter can be
   
     0      no notification is sent
     1      a notification is sent

 **Example:**
 The following example adds the position 'DesignPattern1' to the
 manufacturing pattern mfgPattern:


   **Parameters:**

     iPointNumber
      The number of the point to deactivate.
 
 **Example:**
 The following example deactivates the point number 2 of the
 manufacturing pattern mfgPattern:


   **Parameters:**

     iAttribute
      The identifier of the attribute to be read.
   **Legal values**: The identifier can be 
   
     JumpDistance      the jump distance of the pattern   
     TopMode           the Top Mode of the pattern   

 **Example:**
 The following example retrieves the attribute 'JumpDistance' of the
 manufacturing pattern mfgPattern:


   **Parameters:**

     iPointNumber
      The number of the point on which the tool axis is set.
 
     oX
      The first coordinate of the tool axis.
 
     oY
      The second coordinate of the tool axis.
 
     oZ
      The third coordinate of the tool axis.
 
 **Example:**
 The following example retrieves the tool axis
 of the point number 3 of manufacturing pattern mfgPattern:


   **Parameters:**

     oNumbers
      The numbers of the points of the pattern.
 
 **Example:**
 The following example retrieves the numbers of the points of the
 manufacturing pattern mfgPattern:


 **Example:**
 The following example removes the part surfaces of the
 manufacturing pattern mfgPattern:


 **Example:**
 The following example reverses the numbering of the
 manufacturing pattern mfgPattern:


   **Parameters:**

     iItemToCopy
      The feature to be copied. It may be a Design Hole or a Manufacturing Hole.
   **Legal values**: The parameter name can be
   
     Diameter   The hole diameter 

     oParameter
      The value of the parameter  
 
 **Example:**
 The following example sets the item to copy 'Hole1' to the
 manufacturing pattern mfgPattern:


   **Parameters:**

     iPointNumber
      The number of the point on which the tool axis is set .
 
     iX
      The first coordinate of the tool axis.
 
     iY
      The second coordinate of the tool axis.
 
     iZ
      The third coordinate of the tool axis.
 
 **Example:**
 The following example sets the Z axis as tool axis
 of the point number 3 of manufacturing pattern mfgPattern:


   **Parameters:**

     iPointNumber
      The number of the point to set as start point.
 
 **Example:**
 The following example sets the point number 2 as the start point of the
 manufacturing pattern mfgPattern:


---
