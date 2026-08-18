# HomePosition (Object)

*** Interface representing a device's Home Position.***  

 **Role**: This interface is used to interact with a device's home positions.
 This includes devices created in using V5 mechanisms or imported from DENEB
 D5. 
   
A home position is a list of values, each value being associated to
 each **Degrees Of Freedom(DOF)** of the device, defining a state for the device
(The list size matches the number of commands that can be simulated).

 With home positions, it is possible to define **Tool tips**. A
 **Tool tip** is a specific device part meant to be in contact with 
 product(s). User may define some device parts as tool tips so that, when 
 they are in collision, the clash is ignored. Tool tips are excluded
 from clash analysis in tools like **DPM Body-in-White**'s weldgun search.

The following code snippet can be used to obtain a home position from a device.

 ---

 ## Method Index
 
    [**GetAssociatedToolTip**](#GetAssociatedToolTip)
  Get the tooltips associated with the home position.
 
    [**GetDOFValues**](#GetDOFValues)
  Get the DOF values for the home position.
 
    [**SetAssociatedToolTip**](#SetAssociatedToolTip)
  Set the tool tip associated with the home position.
 
    [**SetDOFValues**](#SetDOFValues)
  Set the DOF values for the home position.

 ## Methods   

   **Parameters:**

     oTipList
      This out parameter contains list of tooltips associated with the home 
position. The list contains a set of device parts.

   Example:  


   **Parameters:**

     oValues
      This contains a list of the current DOF values.
   Please note that values are expressed as:

- **meters** for length values
- **radians** for angle values

   angles in radians.

   Example:  


   **Parameters:**

     iTipList
      This parameter contains list of associated tooltips (device parts
 meant to be ignored during clash analysis).

   Example:  


   **Parameters:**

     oValues
      This contains a list of the current DOF values.
   Please note that values are expressed as:

- **meters** for length values
- **radians** for angle values

   Example:  


---
