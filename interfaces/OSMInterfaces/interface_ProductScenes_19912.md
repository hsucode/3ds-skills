# ProductScenes (Object)

*** A collection of ProductScenes contained in a given ProductDocument.***  

---

 ## Method Index
 
    [**AddProductSceneFull**](#AddProductSceneFull)
  Creates a new FULL scene from a set of products and adds it to the ProductScenes collection.
 
    [**AddProductScenePartial**](#AddProductScenePartial)
  Creates a new DELTA scene from a set of products and adds it to the ProductScenes collection.
 
    [**Item**](#Item)
  Returns a scene using its index or its name from the ProductScenes collection.
 
    [**Remove**](#Remove)
  Removes a product-scene from the ProductScenes collection.

 ## Methods   

   **Parameters:**

     iName
       The name of the new scene
 
     iReferenceProducts
       Products used as root nodes of the new scene

   **Returns:** 
       The created new full scene
 
   Example:  


   **Parameters:**

     iName
       The name of the new scene
 
     iReferenceProducts
       Products used as root nodes of the new scene

   **Returns:** 
       The created new delta scene
 
   Example:  


   **Parameters:**

     iIndex
       The index or the name of the ProductScene to retrieve from the collection of ProductScenes.
    As a numerics, this index is the rank of the ProductScene in the collection.
    The index of the first ProductScene in the collection is 1, and
    the index of the last ProductScene is Count.
    As a string, it is the name you assigned to the ProductScene.

   **Returns:** 
       The retrieved ProductScene.
 
   Example:  


   **Parameters:**

     iScene
      The scene to remove.

   Example:  


---
