# BasicComponent (Object)

*** Interface designed to manage Analysis Basic Components**.*  

 A **Basic Component** is the low level of physical descriptive data.
 It is a "brick" dedicated to build the **Analysis Entity** or an **Analysis Set** .  
 
 A **Basic Components** can contain several **Blocks**.
 A **Block** is identified by a label.
 It contains entity data of the same type, organized in superimposed tables.
 
 To create **Analysis Entities** with a complex structure, we have also created
 a particular **Basic Component** dedicated to encapsulate other **Basic Components**.---

 ## Property Index
 
    [**AnalysisSupports**](#AnalysisSupports)
  Returns the list of Analysis Supports.
 
    [**BasicComponents**](#BasicComponents)
  Returns the collection of Basic Components agregated by the basic component.
 
    [**Entities**](#Entities)
  Returns the collection of Entities agregated by the basic component.
 
    [**Type**](#Type)
  Returns the type of the Basic Component.

 ## Method Index
 
    [**AddSupportFromProduct**](#AddSupportFromProduct)
  Creates a new support and add it to the description of the basic component.
 
    [**AddSupportFromPublication**](#AddSupportFromPublication)
  Creates a new support and add it to the description of the Basic Component.
 
    [**AddSupportFromReference**](#AddSupportFromReference)
  Creates a new support and add it to the description of the basic component.
 
    [**GetColumnsNumber**](#GetColumnsNumber)
  Return one of the dimensions information of the Basic Component structure.
 
    [**GetLayersNumber**](#GetLayersNumber)
  Return one of the dimensions information of the Basic Component structure.
 
    [**GetLinesNumber**](#GetLinesNumber)
  Return one of the dimensions information of the Basic Component structure.
 
    [**GetValue**](#GetValue)
  Return the value corresponding to the given coordinates.
 
    [**SetDimensions**](#SetDimensions)
  Sets the dimensions of the basic component.
 
    [**SetReference**](#SetReference)
  Sets the reference corresponding to the given component.
 
    [**SetValue**](#SetValue)
  Set the value corresponding to the given coordinates.

 ## Properties   

   **Returns:** 
    The string that represent the Basic Component type.

 ## Methods   

   **Parameters:**

     iProduct
     the CATIA Product that represent the object to linked.  
 
     iSupport
     the CATIA Reference that represent the object to linked.  

   **See also:** 
   , 

   **Parameters:**

     iProduct
     the CATIA Product that represent the object to linked.  
 
     iPublication
     the CATIA Publication that represent the object to linked.  

   **See also:** 
   , 

   **Parameters:**

     iReference
    the CATIA Reference that represent the object to linked.  
 
     iSupport
     the CATIA Reference that represent the object to linked.  

   **See also:** 
   , 

   **Parameters:**

     oColumnsNumber
    = Number of Columns.

   **Parameters:**

     oLayersNumber
    = Number of Layers.

   **Parameters:**

     oLinesNumber
    = Number of lines.

   **Parameters:**

     iLabel
    = Label of the block containing the value.  
 
     iLineIndex
    = line index of the value.  
 
     iColumnIndex
    = column index of the value.  
 
     iLayerIndex
    = layer index of the value.  
 If the the component has a single value, set these 3 parameters
 to 0.  

   **Parameters:**

     iLineCount
     Number of lines.  
 
     iColumnCount
     Number of columns.  
 
     iLayerCount
     Number of layers.  

   **Parameters:**

     iLabel
     The label of the block containing the value.  
 
     iLineIndex
     The line index of the value.  
 
     iColumnIndex
     The column index of the value.  
 
     iLayerIndex
     The layer index of the value.  
 If the the component has a single value, assign 0 to the 3 parameters.

   **Parameters:**

     iLabel
    = Label of the block containing the value.  
 
     iLineIndex
    = line index of the value.  
 
     iColumnIndex
    = column index of the value.  
 
     iLayerIndex
    = layer index of the value.  
 If the the component has a single value, set these 3 parameters
 to 0.  

---
