# DrawingSheets (Object)

 A collection of all the drawing sheets currently managed by the
 drawing document.  

 **Warning**: This interface is not available with 2D Layout for 3D Design.---

 ## Property Index
 
    [**ActiveSheet**](#ActiveSheet)
  Returns the active drawing sheet of the drawing document.

 ## Method Index
 
    [**Add**](#Add)
  Creates a drawing sheet and adds it to the DrawingSheets collection.
 
    [**AddDetail**](#AddDetail)
  Creates a detail drawing sheet and adds it to the DrawingSheets collection.
 
    [**Item**](#Item)
  Returns a drawing sheet using its index or its name from the DrawingSheets collection.
 
    [**Remove**](#Remove)
  Removes a drawing sheet from the DrawingSheets collection.

 ## Properties   

 **Example:**
 
 The following example retrieves in SheetToWorkIn
 the active drawing sheet of the drawing document named CATDrawing1.


 ## Methods   

   **Parameters:**

     iDrawingSheetName
      The name to assign to the created DrawingSheet object

   **Returns:** 
    The created drawing sheet 
 **Example:**
 
 The following example creates a drawing sheet named FirstSheet
 and retrieved in MySheet 
 in the drawing sheet collection of the document named CATDrawing1.


   **Parameters:**

     iDrawingSheetName
      The name to assign to the created detail DrawingSheet object

   **Returns:** 
    The created drawing sheet 
 **Example:**
 
 The following example creates a detail drawing sheet named FirstSheet
 and retrieved in MySheet 
 in the drawing sheet collection of the document named CATDrawing1.


   **Parameters:**

     iIndex
      The index or the name of the drawing sheet to retrieve from
   the collection of drawing sheets.
   As a numerics, this index is the rank of the drawing sheet
   in the collection.
   The index of the first drawing sheet in the collection is 1, and
   the index of the last drawing sheet is Count.
   As a string, it is the name you assigned to the drawing sheet using
   the 

 property or when creating it using   the 
 method. 
   **Returns:** 
    The retrieved drawing sheet 
 **Example:**
 
 This example retrieves in ThisDrawingSheet the third drawing sheet,
 and in ThatDrawingSheet the drawing sheet named
 MySheet in the drawing sheet collection of the active document,
 supposed to be a drawing document.


   **Parameters:**

     iIndex
      The index or the name of the drawing sheet to remove from
   the collection of drawing sheets.
   As a numerics, this index is the rank of the drawing sheet
   in the collection.
   The index of the first drawing sheet in the collection is 1, and
   the index of the last drawing sheet is Count.
   As a string, it is the name you assigned to the drawing sheet using
   the 

 property or when creating it using   the 
 method. 
 **Example:**
 
 The following example removes the second drawing sheet and the drawing sheet named
 SheetToBeRemoved in the drawing sheet collection
 of the active document, supposed to be a drawing document.


---
