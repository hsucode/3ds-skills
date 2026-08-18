# Products (Object)

 The collection of the Product objects contained in a given
 Product object of a ProductDocument object.  

 A Product object can aggregate one or zero Products collection.---

 ## Method Index
 
    [**AddComponent**](#AddComponent)
  Creates a component and adds it to the Products collection.
 
    [**AddComponentsFromFiles**](#AddComponentsFromFiles)
  Creates a component for each file.
 
    [**AddExternalComponent**](#AddExternalComponent)
  Creates a component from the root product of 
 another ProductDocument object.
 
    [**AddNewComponent**](#AddNewComponent)
 	 Creates a component from the root product of 
 a new ProductDocument object.
 
    [**AddNewProduct**](#AddNewProduct)
  Creates a Product reference object.
 
    [**Item**](#Item)
  Returns a product from its index in the Products collection.
 
    [**Remove**](#Remove)
  Removes a product from the Products collection.
 
    [**ReplaceComponent**](#ReplaceComponent)
  Creates a component which replace the given one.
 
    [**ReplaceProduct**](#ReplaceProduct)
  Creates a component which replace the given one.

 ## Methods   

   **Parameters:**

     iReferenceProduct
      The product used as reference

   Example:  


   **Parameters:**

     iFilesList
      The paths of the files used to retrieve the reference or the
   shape of th component
 
     iMethod
      A string describing the expected type of the files

   **Parameters:**

     iProductDocument
      The product document whose root object is to be used as reference
   to create the component

   Example:  


   **Parameters:**

     iProductDocument
      The product document whose root object is to be used as reference
   to create the component

   Example:  


   **Parameters:**

     iPartNumber
      The part number of the product to be created and added to the 
   to the collection

   Example:  


   **Parameters:**

     iIndex
      The index of the product to retrieve in the collection of products.
   This index can either be the rank of the product in the collection
   or the name you assign to the product.
   As a numerics, this index is the rank of the product 
   in the collection.
   The index of the first product in the collection is 1, and
   the index of the last product is Count.
   As a string, it is the name you assigned to the product using
   the 

 property  
   **Returns:** 
    The retrieved product 
   Example:  


   **Parameters:**

     iIndex
      The index of the product to remove.
   This index can either be the rank of the product in the collection
   or the name you assigned to the product.
   As a numerics, this index is the rank of the product 
   in the collection.
   The index of the first product in the collection is 1, and
   the index of the last product is Count.
   As a string, it is the name you assigned to the product using
   the 

 property  
   Example:  


   **Parameters:**

     iOldComponent
      The component which will be replaced
 
     iFilePath
      the document to replace with
 
      iMultiInstances
      Parameter to set to True if all instances are to be replaced, or to False otherwise. 
   Returns the component replacing iOldComponent
   
Note:
   Part Number conflict will be resolved automatically.

   **Parameters:**

     iOldComponent
      The component which will be replaced
 
     iNewReference
      the reference whom the old copmponent will be reconnected
 
      iMultiInstances
      Parameter to set to True if all instances are to be replaced, or to False otherwise. 
   Returns the component replacing iOldComponent

---
