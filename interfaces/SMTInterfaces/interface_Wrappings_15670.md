# Wrappings (Object)

*** Interface to compute Wrappings***  

---

 ## Method Index
 
    [**Add**](#Add)
  Compute a wrapping on the selected products.
 
    [**CleanUp**](#CleanUp)
  Cleans up.
 
    [**ComputeAWrapping**](#ComputeAWrapping)
  Compute a wrapping on the selected products.
 
    [**ComputeAWrappingWithAReference**](#ComputeAWrappingWithAReference)
  Compute a wrapping on the selected products, according to a reference product.
 
    [**WrappingShapeName**](#WrappingShapeName)
  Returns the name of the associated shape.

 ## Methods   

   **Parameters:**

     iProductToWrapping
      The selected products on which you want to perform a wrapping.
 
     iAccuracy
      The grain accuracy.
 
     iRatio
      The ratio.
 
     iShapeName
      The associated shape name.
 
     iActivatedShape
      Do we activate the shape ?
 
     iDefaultShape
      Do we activate the shape as default shape ?

   **Returns:** 
       oWrapping: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform a wrapping.
 
     iAccuracy
      The grain accuracy.
 
     iRation
      The ratio.
 
     iAccuracyForSimplification
      The accuracy for the simplification. equals -1 if no simplification
   is to be performed.

   **Returns:** 
       WrappingDocument: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform a wrapping.
 
     iReferenceProduct
      Product taken as a reference.
 
     iAccuracy
      The grain accuracy.
 
     iRation
      The ratio.
 
     iAccuracyForSimplification
      The accuracy for the simplification. equals -1 if no simplification
   is to be performed.

   **Returns:** 
       WrappingDocument: Document containing the result.
