# FastenerGroup (Object)

*** ***  

---

 ## Property Index
 
    [**Color**](#Color)
  Sets the color of the fasteners.
 
    [**Style**](#Style)
 Sets the CGR Style representation for the Spot Welds in the 3D Viewer.
 
    [**Symbol**](#Symbol)
 Sets the symbol for representation for the Spot Welds in the 3D Viewer.

 ## Method Index
 
    [**GetCount**](#GetCount)
  Returns the number of entities in the fastener group of the Type.
 
    [**GetItems**](#GetItems)
  Returns the entities in the fastener group of the type which is input.
 
    [**GetJoinedPartNames**](#GetJoinedPartNames)
  Returns the list of part names joined by fastener.
 
    [**GetPart**](#GetPart)
  Returns the product at the specified index from the list of parts joined by fastener group.
 
    [**Hide**](#Hide)
  Hides all the entities in the fastener group.
 
    [**NumberOfJoiningParts**](#NumberOfJoiningParts)
  Returns the number of parts joined by the fastener group.
 
    [**Show**](#Show)
  Shows all the entities in the fastener group.

 ## Properties   

 **Example:**
 
 This example sets the Color type of all the fasteners to red


   **Parameters:**

     *iStyle*Type
    of the CGR Style to be used for representation. 
  
	The valid set of Styles are :- 

  - As specified in XML in tools-options page

 **Example:**
 
 This example sets the CGR Style type of all the fasteners
 to Sphere provided it is available in XML file


   **Parameters:**

     *iSymbol*Type
    of the symbol to be used for representation. 
  
	The valid set of symbols are :- 
	
  - 	CROSS 
  - 	PLUS 
  - 	CONCENTRIC 
  - 	COINCIDENT 
  - 	FULLCIRCLE 
  - 	FULLSQUARE 
  - 	STAR 
  - 	DOT 
  - 	SMALLDOT 

 **Example:**
 
 This example sets the Symbol type of all the fasteners to FULLSquare


 ## Methods   

   **Parameters:**

     oNumOfEntities
      The number of Entities

 **Example:**
 
 This example gets number of welds in the fastener Group

 This example gets number of FastenerGroups in the fastener Group


 **Example:**
 
 This example gets welds in the fastener Group

 This example gets the FastenerGroups in the fastener Group


   **Parameters:**

     oListOfParts
      The list of parts

 **Example:**
 
 This example gets list of parts joined by fastener


   **Parameters:**

     index
      Index should be greater than equal to 1.

 **Example:**
 
 This example gets the part at index 1


 **Example:**
 
 This example hides all the welds in the fastener Group


   **Parameters:**

     oNumOfParts
      The number of parts

 **Example:**
 
 This example gets number of parts joined by fastener


 **Example:**
 
 This example shows all the welds in the fastener Group


---
