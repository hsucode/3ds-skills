# DesignTable (Object)

***   Represents the DesignTable object.***  

---

 ## Property Index
 
    [**ColumnsNb**](#ColumnsNb)
  Returns the nb of columns in the design table file.
 
    [**Configuration**](#Configuration)
  Returns or sets the current configuration.
 
    [**ConfigurationsNb**](#ConfigurationsNb)
  Returns the number of design table configurations.
 
    [**CopyMode**](#CopyMode)
  Returns or sets whether the data contained in the file must be 
 included inside the CATIA model.
 
    [**FilePath**](#FilePath)
   Returns or sets the path of the design table (read/write property).

 ## Method Index
 
    [**AddAssociation**](#AddAssociation)
  Adds an association between a parameter iParameter and a 
 column of the design table.
 
    [**AddNewRow**](#AddNewRow)
  Adds a row in the design table source file.
 
    [**CellAsString**](#CellAsString)
  Returns the content of a specific cell.
 
    [**RemoveAssociation**](#RemoveAssociation)
  Removes an existing association.
 
    [**Synchronize**](#Synchronize)
  Synchronizes the design table with its source file.

 ## Properties   

 ## Methods   

   **Parameters:**

     iParameter
    The parameter.
 
     iSheetColumn
    The name of the column to be associated with the parameter.

   **Returns:** 
    S_OK if succeeded, E_FAIL else.

   **Parameters:**

     iRow
    the index of the row where the cell is located. 
     iColumn
    the index of the column where the cell is located.

   **Parameters:**

     iSheetColumn
    The name of an associated column.
