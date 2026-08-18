# Layout2DSheets (Object)

*** A collection of all the Layout sheets 2DL currently managed by the LayoutRoot.***  

---

 ## Property Index
 
    [**ActiveSheet**](#ActiveSheet)
  Returns the active Layout sheet of the Layout document.

 ## Method Index
 
    [**Add**](#Add)
  Creates a Layout sheet and adds it to the Layout2DSheets collection.
 
    [**AddDetail**](#AddDetail)
  Creates a detail Layout sheet 2DL and adds it to the LayoutSheets2DL collection.
 
    [**Item**](#Item)
  Returns a Layout sheet using its index or its name from the Layout2DSheets collection.
 
    [**Remove**](#Remove)
  Removes a Layout2Dsheet from the Layout2DSheets collection.

 ## Properties   

 **Example:**
 
 The following example shows how to get the active sheet
 and retrieved in MySheet in the Layout sheet collection of the layout root of Part
 supposed to be in the active document


 ## Methods   

   **Parameters:**

     iLayoutSheetName
      The name to assign to the created Layout2DSheet object

   **Returns:** 
    The created Layout sheet 
 **Example:**
 
 The following example creates a Layout sheet named FirstSheet
 and retrieved in MySheet in the Layout sheet collection of the layout root of Part
 supposed to be in the active document


   **Parameters:**

     iLayoutSheetName
      The name to assign to the created detail LayoutSheet object

   **Returns:** 
    The created layout sheet 
 **Example:**
 
 The following example creates a detail Layout sheet named FirstSheet
 and retrieved in MySheet in the Layout sheet collection of the layout root of Part
 supposed to be in the active document


   **Parameters:**

     iIndex
      The index or the name of the Layout sheet to retrieve from
   the collection of Layout sheets.
   As a numerics, this index is the rank of the Layout sheet
   in the collection.
   The index of the first Layout sheet in the collection is 1, and
   the index of the last Layout sheet is Count.
   As a string, it is the name you assigned to the Layout sheet using
   the 

 property or when creating it using   the 
 method. 
   **Returns:** 
    The retrieved Layout sheet 
 **Example:**
 
 This example retrieves in ThisLayoutSheet the third Layout sheet,
 and in ThatLayoutSheet the Layout sheet named
 MySheet in the Layout sheet collection of the layout root of Part
 supposed to be in the active document.


   **Parameters:**

     iIndex
      The index or the name of the Layout sheet to remove from
   the collection of Layout sheets.
   As a numerics, this index is the rank of the Layout sheet
   in the collection.
   The index of the first Layout sheet in the collection is 1, and
   the index of the last Layout sheet is Count.
   As a string, it is the name you assigned to the Layout sheet using
   the 

 property or when creating it using   the 
 method. 
 **Example:**
 
 The following example removes the second Layout sheet and the Layout sheet named
 SheetToBeRemoved in the Layout sheet collection of the layout root of Part
 supposed to be in the active document.


---
