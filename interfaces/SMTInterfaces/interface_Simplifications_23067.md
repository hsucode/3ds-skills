# Simplifications (Object)

***   Interface to compute Simplifications.***  

---

 ## Method Index
 
    [**ComputeSimplification**](#ComputeSimplification)
  Computes a simplification on the selected products.
 
    [**ComputeSimplificationWithAReference**](#ComputeSimplificationWithAReference)
  Computes a simplification on the selected products, according to a reference product.
 
    [**SimplificationShapeName**](#SimplificationShapeName)
  Returns the name of the associated shape.

 ## Methods   

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the simplification.
 
     iAccuracy
      Accuracy for simplification.

   **Returns:** 
       SimplificationDocument: Document containing the result.

   **Parameters:**

     iGroupOfSelectedProducts
      The selected products on which you want to perform the simplification.
 
     iReferenceProduct
      Product taken as a reference.
 
     iAccuracy
      Accuracy for simplification.

   **Returns:** 
       SimplificationDocument: Document containing the result.
