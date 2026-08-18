# DMOOffsets (Object)

***   Interface to access a CATIADMOOffsets and compute Offsets***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new Offset and adds it to the DMOOffsets collection.
 
    [**AddOffsetFromVectors**](#AddOffsetFromVectors)
  Creates a new Offset from a set of vectors, and adds it to the DMOOffsets collection.
 
    [**CleanUp**](#CleanUp)
  Cleans up.
 
    [**ComputeAnOffset**](#ComputeAnOffset)
  Compute a offset on the selected products.
 
    [**ComputeAnOffsetFromVectors**](#ComputeAnOffsetFromVectors)
  Compute an offset on the selected products, according to some vectors

    [**ComputeAnOffsetFromVectorsWithAReference**](#ComputeAnOffsetFromVectorsWithAReference)
  Compute an offset on the selected products, according to some vectors and a reference product.
 
    [**ComputeAnOffsetWithAReference**](#ComputeAnOffsetWithAReference)
  Compute an offset on the selected products, according to a reference product.
 
    [**OffsetShapeName**](#OffsetShapeName)
  Returns the name of the associated shape.

 ## Methods   

   **Returns:** 
    The created offset 
 **Example:**
 
 The following example creates an offset newOffset
 in the Offset collection.


   **Returns:** 
    The created offset 
 **Example:**
 
 The following example creates an offset newOffset
 in the Offset collection.


   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the offset.
 
     iOffset
      Offset value.
 
     iUseConstraints
      Do we use normals constraints or not ?
 
     iConstraints
      Constraints array.

   **Returns:** 
       OffsetDocument: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the offset.
 
     iOffsetVectors
      Vectors taken into account for the computation
 
     iOffsetValues
      Offset values.

   **Returns:** 
       OffsetDocument: Document containing the result.

   **Parameters:**

     iGroupOfSelectedProducts
      The selected products on which you want to perform the offset.
 
     iReferenceProduct
      The reference product.
 
     iOffsetVectors
      Vectors taken into account for the computation
 
     iOffsetValues
      Offset values.

   **Returns:** 
       OffsetDocument: Document containing the result.

   **Parameters:**

     iGroupOfSelectedProducts
      The selected products on which you want to perform the offset.
 
     iReferenceProduct
      The reference product.
 
     iOffset
      Offset value.
 
     iUseConstraints
      Do we use normals constraints or not ?
 
     iConstraints
      Constraints array.

   **Returns:** 
       OffsetDocument: Document containing the result.
