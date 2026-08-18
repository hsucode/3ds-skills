# ProductScene (Object)

*** Represent the Product-Scene.***  

 A Product-Scene stores a state of a product in a given ProductDocument.
 This state is composed of product properties, graphical attibutes, activation status
 and position for each component of the product.---

 ## Property Index
 
    [**Type**](#Type)
  Returns the type of the Product-Scene.

 ## Method Index
 
    [**Copy**](#Copy)
  Creates another Product-Scene from the current one with the possibility to have a different mode.
 
    [**ExistsInScene**](#ExistsInScene)
  Returns whether the product has overloaded attributes in the Product-Scene.
 
    [**GetSceneProductData**](#GetSceneProductData)
  Returns the SceneProductData associated to the given product in the Product-Scene.

 ## Properties   

 ## Methods   

   **Parameters:**

     iType
       The Product-Scene type

   **Returns:** 
       The Product-Scene created from the current one.
 
   Example:  


   **Parameters:**

     iProduct
       The product

   **Returns:** 
       True if the Product-Scene overloads some of the product attributes.
 
   Example:  


   **Parameters:**

     iProduct
       The product

   **Returns:** 
       The SceneProductData associated to the given product.
 
   Example:  


---
