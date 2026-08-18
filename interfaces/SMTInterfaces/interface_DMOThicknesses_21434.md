# DMOThicknesses (Object)

***   Interface to access a CATIADMOThicknesses and compute Thicknesses***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new Silhouette and adds it to the DMOThicknesses collection.
 
    [**ComputeAThickness**](#ComputeAThickness)
  Compute a thickness on the selected products.
 
    [**ComputeAThicknessWithAReference**](#ComputeAThicknessWithAReference)
  Compute a thickness on the selected products, according to a reference product.
 
    [**ComputeThickness**](#ComputeThickness)
  Compute a thickness on the selected products.
 
    [**ComputeThicknessWithReference**](#ComputeThicknessWithReference)
  Compute a thickness on the selected products, according to a reference product.
 
    [**ThicknessShapeName**](#ThicknessShapeName)
  Returns the name of the associated shape.

 ## Methods   

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the thickness.
 
     iThickness1
      First thickness value.
 
     iThickness2
      Second thickness value. **Old way**
 
     iUseConstraints
      Do we use normals constraints or not ?
 
     iConstraints
      Constraints array.

   **Returns:** 
       ThicknessDocument: Document containing the result.

   **Parameters:**

     iGroupOfSelectedProducts
      The selected products on which you want to perform the thickness.
 
     iReferenceProduct
      The reference product.
 
     iThickness1
      First thickness value.
 
     iThickness2
      Second thickness value. **Old way**
 
     iUseConstraints
      Do we use normals constraints or not ?
 
     iConstraints
      Constraints array.

   **Returns:** 
       ThicknessDocument: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the thickness.
 
     iThickness1
      First thickness value.
 
     iThickness2
      Second thickness value.
 
     iUseConstraints
      Do we use normals constraints or not ?
 
     iConstraints
      Constraints array.

   **Returns:** 
       ThicknessDocument: Document containing the result.

   **Parameters:**

     iGroupOfSelectedProducts
      The selected products on which you want to perform the thickness.
 
     iReferenceProduct
      The reference product.
 
     iThickness1
      First thickness value.
 
     iThickness2
      Second thickness value.
 
     iUseConstraints
      Do we use normals constraints or not ?
 
     iConstraints
      Constraints array.

   **Returns:** 
       ThicknessDocument: Document containing the result.
