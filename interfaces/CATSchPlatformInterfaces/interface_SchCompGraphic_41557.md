# SchCompGraphic (Object)

***  Manage the graphical representation of a schematic component.***  

---

 ## Method Index
 
    [**Activate**](#Activate)
  To add a new image to an existing object.
 
    [**AddGraphicalRepresentation**](#AddGraphicalRepresentation)
  Add a graphical representation to a component.
 
    [**Deactivate**](#Deactivate)
  To remove an image to an existing object.
 
    [**ListGraphicalImages**](#ListGraphicalImages)
  List all graphical images (instances of the rep) of a component.
 
    [**ListGraphicalRepresentations**](#ListGraphicalRepresentations)
  List all graphical representation of a component.
 
    [**RemoveGraphicalRepresentation**](#RemoveGraphicalRepresentation)
  Remove a graphical representation from a component.
 
    [**Switch**](#Switch)
  Replace the input image object with an image of the graphical
 representation with the input name.
 
    [**SwitchAll**](#SwitchAll)
  Replace all occurances of the images of this component with those of
 the graphical representation with the input name.

 ## Methods   

   **Parameters:**

     iGRRName
      The name of the graphic representation
 
     iDb2WhereAt
      The x-y coordinates of the image position. If NULL, the image
   will be positioned at the origin.
 
     oGRR
      Pointer to the new graphical image of the component.

   Example:  


   **Parameters:**

     iGRRToAdd
      The graphical representation to be added to the component.

   Example:  


   **Parameters:**

     iGRR
      The graphical image to be removed from the component. 
 
     iDb2WhereAt
      The x-y coordinates of the image position. If NULL, the image
   will be positioned at the origin.

   Example:  


   **Parameters:**

     oLGRR
      A list of graphical images
   (members are CATISchGRRComp interface pointers).

   Example:  


   **Parameters:**

     oLGRR
      A list of graphical representations
   (members are CATISchGRRComp interface pointers).

   Example:  


   **Parameters:**

     iGRRToRemove
      The graphical representation to be removed from the component.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical image to be switched.
 
     oGRR
      Pointer to the new graphical image of the component.

   Example:  


   **Parameters:**

     iGRRName
      The name of the graphical representation

   Example:  


---
