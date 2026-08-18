# DrawingComponents (Object)

   A collection of all the drawing components (ditto) currently managed by a
 drawing view of drawing sheet in a drawing document.  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a drawing component instance and adds it to the DrawingComponents collection.
 
    [**Item**](#Item)
  Returns a drawing component instance using its index or its name from the DrawingComponents collection.
 
    [**Remove**](#Remove)
  Removes a drawing component from the DrawingComponents collection.

 ## Methods   

   **Parameters:**

     iDrawingComponentRef
      The view (i.e. the detail) that is the component reference .
   This view also called a detail MUST belong to a sheet of component references (i.e. details)
 
     iPositionX,iPositionY
      The drawing component x and y coordinates, expressed in millimeters,
   with respect to the drawing view coordinate system

   **Returns:** 
    The created drawing component instance 
 
 **Example:**
 
 The following example creates a drawing component instance with a given component reference MyComponentRef
 coming from a Sheet of component references (i.e. details) SheetComponentRef 
 and retrieved in MyComponentInst in the drawing view collection
 of the MyView drawing view.
 This view belongs to the drawing view collection of the drawing sheet


   **Parameters:**

     iIndex
      The index or the name of the drawing component instance to retrieve from
   the collection of drawing components.
   As a numerics, this index is the rank of the drawing component instance
   in the collection.
   The index of the first drawing component instance in the collection is 1, and
   the index of the last drawing component instance is Count.
   As a string, it is the name you assigned to the drawing component instance using
   the 

 property  
   **Returns:** 
    The retrieved drawing component instance 
 
 **Example:**
 
 This example retrieves in ThisDrawingComponent the second drawing component instance,
 MyView in the drawing view collection of the active sheet
 in the active document, supposed to be a drawing document.


   **Parameters:**

     iIndex
      The index of the drawing component to remove from
   the collection of drawing components.
   As a numerics, this index is the rank of the drawing component
   in the collection.
   The index of the first drawing component instance in the collection is 1, and
   the index of the last drawing component instance is Count.
   As a string, it is the name you assigned to the drawing component using
   the 

 property  
 
 **Example:**
 
 The following example removes the third drawing component instance 
 in the drawing component collection of the active view
 of the active document, supposed to be a drawing document.


---
