# MfgAssembly (Object)

***   This Interface represents a Manufacturing Assembly.***  

 **Role**: It gives access to the C++ DNBIMfgAssembly interface methods
 Such as 
 
 -  set and get the Name and PartNumber 
 -  get the type   -  get the assigned parts 
 -  add and remove the assigned parts 

 **Example:**
 
 This example fetches an instance of a Manufacturing Assembly from a selected Activity


---

 ## Property Index
 
    [**Count**](#Count)
  Returns the number of assigned Parts (can be fetched via 
 
    [**MAName**](#MAName)
  Returns or sets the Name of the Manufacturing Assembly.
 
    [**MAPartNumber**](#MAPartNumber)
  Returns or sets the Part Number of the Manufacturing Assembly.
 
    [**MAType**](#MAType)
  Returns the Type of the Manufacturing Assembly.

 ## Method Index
 
    [**AddPart**](#AddPart)
  Assignes a part (Product, Resource or other MA/MK) to the Manufacturing Assembly.
 
    [**Item**](#Item)
  Returns one assigned Part (Product, Resource or other MA/MK) of the Manufacturing Assembly.
 
    [**RemovePart**](#RemovePart)
  Removes a part (Product, Resource or other MA/MK) from the Manufacturing Assembly.

 ## Properties   

 **Example:**
 
 This example fetches the Number of assigned Parts of a Manufacturing Assembly


 **Example:**
 
 This example fetches the Name of a Manufacturing Assembly


 This example sets the Name of a Manufacturing Assembly


 **Example:**
 
 This example fetches the Part Number of a Manufacturing Assembly


 This example sets the Part Number of a Manufacturing Assembly


 **Example:**
 
 This example fetches the Type of a Manufacturing Assembly


 ## Methods   

   **Parameters:**

     iItem
      The item to be assigned

 **Example:**
 
 This example adds a product to the assigned Parts of a Manufacturing Assembly


   **Parameters:**

     iIndex
      The index to the item to be returned

   **Returns:** 
      The assigned item

 **Example:**
 
 This example cycles through the list of assigned Parts of a Manufacturing Assembly


   **Parameters:**

     iItem
      The item to be removed

 **Example:**
 
 This example removes a product from the assigned Parts of a Manufacturing Assembly


---
