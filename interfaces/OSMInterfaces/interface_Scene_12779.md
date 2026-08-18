# Scene (Object)

*** Represent the scene.***  

 A scene stores a state of a product in a given ProductDocument.
 This state is composed of product properties, graphical attibutes, activation status
 and position for each component of the product.---

 ## Method Index
 
    [**GetDefinition**](#GetDefinition)
  Returns the product's definition.
 
    [**GetDescription**](#GetDescription)
  Returns the product's description.
 
    [**GetMasterShapeRepresentation**](#GetMasterShapeRepresentation)
  Retrieves the product's master shape representation.
 
    [**GetMove**](#GetMove)
  Returns the product's move object.
 
    [**GetNomenclature**](#GetNomenclature)
  Returns the product's nomenclature.
 
    [**GetPartNumber**](#GetPartNumber)
  Returns the product's part number.
 
    [**GetPosition**](#GetPosition)
  Returns the product's position object in the scene.
 
    [**GetRevision**](#GetRevision)
  Returns the product's revision number.
 
    [**GetSource**](#GetSource)
  Returns the product's source.
 
    [**HasAMasterShapeRepresentation**](#HasAMasterShapeRepresentation)
  Returns whether the product has a master shape representation in the scene.
 
    [**UpgradeToFull**](#UpgradeToFull)
  Create a ProductScene in Full mode from the current Scene.
 
    [**UpgradeToPartial**](#UpgradeToPartial)
  Create a ProductScene in Partial mode from the current Scene.

 ## Methods   

   **Parameters:**

     iProduct
       The product.

   **Returns:** 
       The product's definition.
 
   Example:  


   **Parameters:**

     iProduct
       The product.

   **Returns:** 
       The product's description.
 
   Example:  


   **Parameters:**

     iProduct.
       The product
 
     iLoadIfNecessary
      Parameter to set to True if the master shape representation
   should be loaded to determine if it exists, or to False otherwise.

   **Returns:** 
       The product's master shape representation.
 
   Example:  


   **Parameters:**

     iProduct
       The product

   **Returns:** 
       The move.
 
   Example:  


   **Parameters:**

     iProduct
       The product.

   **Returns:** 
       The product's nomenclature.
 
   Example:  


   **Parameters:**

     iProduct
       The product.

   **Returns:** 
       The product's part number.
 
   Example:  


   **Parameters:**

     iProduct
       The product

   **Returns:** 
       The position.
 
   Example:  


   **Parameters:**

     iProduct
       The product.

   **Returns:** 
       The product's revision number.
 
   Example:  


   **Parameters:**

     iProduct
       The product.

   **Returns:** 
       The product's source.
 
   Example:  


   **Parameters:**

     iProduct
       The product

   **Returns:** 
       True if the product has a master shape representation.
 
   Example:  


   **Returns:** 
       The new ProductScene.
 
   Example:  


   **Returns:** 
       The new ProductScene.
 
   Example:  


---
