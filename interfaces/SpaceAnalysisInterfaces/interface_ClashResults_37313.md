# ClashResults (Object)

***   A collection of all ClashResult objects currently managed by the application.***  

 The results linked to a specification are not managed thru this collection (see  ). The method GetTechnologicalObject("ClashResults") on the root product, allows you to retrieve this collection.
---

 ## Method Index
 
    [**AddFromXML**](#AddFromXML)
  Creates a ClashResult object from a XML file
 and adds it to the ClashResults collection.
 
    [**Item**](#Item)
  Returns a ClashResult object using its index or its name from the ClashResults collection.
 
    [**Remove**](#Remove)
  Removes a ClashResult object from the ClashResults collection.

 ## Methods   

   **Parameters:**

     iPath
       The path of the XML file.
 
     iType
       The type of import.

   **Returns:** 
       The created ClashResult
 
   Example:  


   **Parameters:**

     iIndex
       The index or the name of the ClashResult to retrieve from the collection of ClashResults.
    As a numerics, this index is the rank of the ClashResult in the collection.
    The index of the first ClashResult in the collection is 1, and
    the index of the last ClashResult is Count.
    As a string, it is the name you assigned to the ClashResult.

   Example:  


   **Parameters:**

     iIndex
       The index or the name of the ClashResult to remove from the collection of ClashResults.
    As a numerics, this index is the rank of the ClashResult in the collection.
    The index of the first ClashResult in the collection is 1, and
    the index of the last ClashResult is Count.
    As a string, it is the name you assigned to the ClashResult.

   Example:  


---
