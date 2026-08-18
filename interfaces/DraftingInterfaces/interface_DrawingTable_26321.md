# DrawingTable (Object)

***  Represents a drawing table in a drawing view.***  

---

 ## Property Index
 
    [**AnchorPoint**](#AnchorPoint)
  Returns or sets the anchor point of a drawing table.
 
    [**Angle**](#Angle)
  Returns or sets the angle orientation of a drawing table.
 
    [**ComputeMode**](#ComputeMode)
  Returns or sets the compute mode of a drawing table.
 
    [**Leaders**](#Leaders)
  Returns the drawing leader collection of the drawing table.
 
    [**NumberOfColumns**](#NumberOfColumns)
  Returns the number of columns of a drawing table.
 
    [**NumberOfRows**](#NumberOfRows)
  Returns the number of rows of a drawing table.
 
    [**x**](#x)
  Returns or sets the x coordinate of the table.
 
    [**y**](#y)
  Returns or sets the y coordinate of the table.

 ## Method Index
 
    [**AddColumn**](#AddColumn)
  Adds a column before the indicated column.
 
    [**AddRow**](#AddRow)
  Adds a row before the indicated row.
 
    [**GetCellAlignment**](#GetCellAlignment)
  Retrieves the alignment of the pointed cell of a drawing table.
 
    [**GetCellBorderType**](#GetCellBorderType)
  Retrieves the drawing text contained in the cell of a drawing table.
 
    [**GetCellName**](#GetCellName)
  Returns the name of a table cell.
 
    [**GetCellObject**](#GetCellObject)
  Retrieves the object contained in the cell of a drawing table.
 
    [**GetCellString**](#GetCellString)
  Returns the string contained in the cell of a drawing table.
 
    [**GetCellsMerge**](#GetCellsMerge)
  Returns the merge cells.
 
    [**GetColumnSize**](#GetColumnSize)
  Returns the width of a column of a drawing table.
 
    [**GetMergeInfos**](#GetMergeInfos)
  Returns informations about a group of merge cells from a cell.
 
    [**GetRowSize**](#GetRowSize)
  Returns the height of a row of a drawing table.
 
    [**InvertMode**](#InvertMode)
  Sets a mode of table inversion.
 
    [**MergeCells**](#MergeCells)
  Merges a group of cells.
 
    [**Move**](#Move)
  Moves the table relatively to its original position.
 
    [**RemoveColumn**](#RemoveColumn)
  Removes the indicated column.
 
    [**RemoveRow**](#RemoveRow)
  Removes the indicated row.
 
    [**Rotate**](#Rotate)
  Rotates the table relatively to its original position.
 
    [**SetCellAlignment**](#SetCellAlignment)
  Sets the pointed cell alignment of a drawing table.
 
    [**SetCellBorderType**](#SetCellBorderType)
  Sets the pointed cell border type of a drawing table.
 
    [**SetCellName**](#SetCellName)
  Sets the name of a table cell.
 
    [**SetCellObject**](#SetCellObject)
  Sets an object in a cell of a drawing table.
 
    [**SetCellString**](#SetCellString)
  Fills in a table cell with a string.
 
    [**SetColumnSize**](#SetColumnSize)
  Sets the width of a column of a drawing table.
 
    [**SetRowSize**](#SetRowSize)
  Sets the height of a row of a drawing table.
 
    [**UnMergeCells**](#UnMergeCells)
  Unmerges a group of cells.

 ## Properties   

   **Parameters:**

     iMode
      The invert mode to apply

 **Example:**
 
 This example sets the anchor point of the drawing table MyTable to
 bottom left.


 **Example:**
 
 This example sets the orientation of the table MyTable to vertical.


 **Example:**
 
 This example sets the compute mode of the drawing table MyTable to OFF.


 **Example:**
 
 This example retrieves in LeaderCollection the collection of
 leaders of the MyTable drawing table.


 **Example:**
 
 This example returns the number of columns of the drawing table MyTable.


 **Example:**
 
 This example returns the number of rows of the drawing table MyTable.


 **Example:**
 
 This example retrieves the x coordinate of the table 
 MyTable drawing table.


 **Example:**
 
 This example sets the y coordinate of the table
 MyTable drawing table to 5 inches.
 You need first to convert the 5 inches into mm.


 ## Methods   

   **Parameters:**

     iCol
      The column before which the new column will be inserted

 **Example:**
 
 This example adds a column after the last one of the drawing table MyTable.


   **Parameters:**

     iRow
      The row before which the new row will be inserted

 **Example:**
 
 This example adds a row beetween the first row and the second row of the
 drawing table MyTable.


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     oAlign
      The alignment type of the cell

 **Example:**
 
 This example retrieves the alignment of the cell (1,3) of the table MyTable.


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     oType
      The type of the cell border

 **Example:**
 
 This example retrieves the border type of the cell (1, 3) of the drawing table
 MyTable.


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     oName
      The cell name

 **Example:**
 
 This example returns the name of the cell (1,2) of the table MyTable.


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     oText
      The object contained in the cell : this object only supports font properties,
   color, line spacing, Super/Sub script. Do not use position and/or orientation
   properties on this object, it is useless.

 **Example:**
 
 This example retrieves the drawing text MyText of the cell (1,3)
 of the table MyTable.


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     oString
      The string contained in the cell

 **Example:**
 
 This example returns the string contained in the cell (1,4) of the table MyTable.


   **Parameters:**

     oListOfMergeCells
    @param oListOfMergeCells   List of merge cells.

 **Example:**
 
 This example returns the merge cells of the drawing table MyTable.


   **Parameters:**

     iCol
      The cell column
 
     oColSize
      The cell width in mm. It corresponds to the size of the widest cell of the column or at least the size set with CATIADrawingTable::SetColumnSize.

 **Example:**
 
 This example returns the width of the column (1) of the drawing table MyTable.


   **Parameters:**

     iRow
    @param iCol   cell of merge
 
     iFirstRow
      Row of the first cell of the group
   Column of the first cell of the group
 
     iNbRowMerge
      Number of rows of the group
 
     iNbColMerge
      Number of columns of the group

 **Example:**
 
 This example returns informations of a group of merge cells from cell (2, 3) of the drawing table MyTable.


   **Parameters:**

     iRow
      The cell row
 
     oRowSize
      The cell height in mm. It corresponds to the size of the highest cell of the row or at least the size set with CATIADrawingTable::SetRowsize.

 **Example:**
 
 This example returns the height of the row (1) of the drawing table MyTable.


 **Example:**
 
 This example swaps the columns of the drawing table MyTable.


   **Parameters:**

     iFirstRow
    @param iFirstCol   First cell of merge
 
     iNbRowMerge
      Number of rows to merge
 
     iNbColMerge
      Number of columns to merge

 **Example:**
 
 This example merges cells from cell (2, 3) to cell (4, 5) of the drawing table MyTable.


   **Parameters:**

     iDeltaX
      The X deviation
 
     ideltaY
      The Y deviation

 **Example:**
 
 This example moves the table MyTable to 20mm in X.


   **Parameters:**

     iCol
      The column to remove

 **Example:**
 
 This example removes the first column of the drawing table MyTable.


   **Parameters:**

     iRow
      The row to remove

 **Example:**
 
 This example removes the third row of the drawing table MyTable.


   **Parameters:**

     iDeltaAngle
      The angle of rotation from the current position

 **Example:**
 
 This example rotates the table MyTable to 45 degrees.


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     iAlign
      The type of alignment to be applied

 **Example:**
 
 This example sets the cell (3,2) alignment of the table MyTable
 to bottom left.


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     iType
      The type of border to be applied 


 **Example:**
 
 This example sets the cell (3,2) border type of the table MyTable
 to right and left. (1+4)


 **Example:**
 
 This example sets the cell (1,1) border type of the table MyTable
 to all border out line (left, top, right and bottom). (1+2+4+8 = 15)


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     iName
      The cell name

 **Example:**
 
 This example sets the name of the cell (1,2) of the table MyTable to "Cell 2".


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     iText
      The Drawing Text to set in the cell

 **Example:**
 
 This example puts the drawing text iText in the cell (1,3)
 of the table MyTable.


   **Parameters:**

     iRow
      The cell row
 
     iCol
      The cell column
 
     iString
      The Text to be set

 **Example:**
 
 This example fills in the cell (3,2) of the table MyTable with "Title".


   **Parameters:**

     iCol
      The cell column
 
     iColSize
      The cell width in mm. If 0, the width is automatic (corresponds to the size of the widest cell of the column).

 **Example:**
 
 This example sets the width of the column (1) of the drawing table MyTable to 20.


   **Parameters:**

     iRow
      The cell row
 
     iRowSize
      The cell height in mm. If 0, the height is automatic (corresponds to the size of the highest cell of the row).

 **Example:**
 
 This example sets the height of the row (1) of the drawing table MyTable to 20.


   **Parameters:**

     iRow
    @param iCol   A cell of a merge

 **Example:**
 
 This example unmerges a group of cells of the drawing table MyTable from the cell (3, 5).


---
