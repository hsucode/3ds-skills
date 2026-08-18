# SchComponent2 (Object)

***  Manage a schematic component.***  

---

 ## Method Index
 
    [**PlaceInSpace**](#PlaceInSpace)
  Place a component in space, unconnected to other objects.
 
    [**PlaceOnObject**](#PlaceOnObject)
  Place a component connected to another component or insert into a route.

 ## Methods   

   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the "Primary" graphical representation will be used.
 
     iDb6Axis[6]
      X-axis of the local axis of the new instance
   Y-axis of the local axis of the new instance
   X-Y coordinates of the orgin of the new instance.
   This axis defines the orientation and location of the new instance
   in space.
 
     iDoc
      Pointer to a document to create the object in. If NULL, the
   document associated with the current Editor will be used.
 
     oNewComponent
      Interface pointer to the new component instance placed.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the "Primary" graphical representation will be used.
 
     iDb6Axis[6]
      X-axis of the local axis of the new instance
   Y-axis of the local axis of the new instance
   X-Y coordinates of the orgin of the new instance.
   This axis defines the orientation and location of the new instance
   in space.
 
     iObjectToConnect
      Pointer to a component to connect the new instance to or a route object
   to insert new component into.
 
     iDoc
      Pointer to a document to create the object in. If NULL, the
   document associated with the current Editor will be used.
 
     oNewComponent
      Interface pointer to the new component instance placed.

   Example:  


---
