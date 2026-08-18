# DrawingViews (Object)

 A collection of all the drawing views currently managed by a
 drawing sheet in a drawing document.  

 **Warning**: This interface is not available with 2D Layout for 3D Design.---

 ## Property Index
 
    [**ActiveView**](#ActiveView)
  Returns the active drawing view of the active drawing sheet.

 ## Method Index
 
    [**Add**](#Add)
  Creates a drawing view and adds it to the drawing view collection.
 
    [**Item**](#Item)
  Returns a drawing view using its index or its name from the DrawingViews collection.
 
    [**Remove**](#Remove)
  Removes a drawing view from the DrawingViews collection.

 ## Properties   

 **Example:**
 
 The following example retrieves in ViewToWorkIn
 the active drawing view
 in the DrawingSheets collection of the document named CATDrawing1


 ## Methods   

   **Parameters:**

     iDrawingViewName
      The name to assign to the created drawing view

   **Returns:** 
    The created drawing view 
 
 **Example:**
 
 The following example creates a drawing view named LeftView
 and retrieved in MyView
 in the drawing view collection of the MySheet drawing sheet.
 This sheet belongs to 
 the drawing sheet collection of the drawing document named
 CATDrawing1.


   **Parameters:**

     iIndex
      The index or the name of the drawing view to retrieve from
   the collection of drawing views.
   As a numerics, this index is the rank of the drawing view
   in the collection.
   The index of the first drawing view in the collection is 1, and
   the index of the last drawing view is Count.
   As a string, it is the name you assigned to the drawing view using
   the 

 property or when creating it using   the 
 method. 
   **Returns:** 
    The retrieved drawing view 
   Example:  


   **Parameters:**

     iIndex
      The index or the name of the drawing view to remove from
   the collection of drawing views.
   As a numerics, this index is the rank of the drawing view
   in the collection.
   The index of the first drawing view in the collection is 1, and
   the index of the last drawing view is Count.
   As a string, it is the name you assigned to the drawing view using
   the 

 property or when creating it using   the 
 method. 
 
 **Example:**
 
 The following example removes the third drawing view and the drawing view
 named TopView in the drawing view collection of the active sheet
 of the active document, supposed to be a drawing document.


---
