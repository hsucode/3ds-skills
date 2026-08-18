# ThreeDCuts (Object)

*** Interface to compute 3D cuts***  

---

 ## Method Index
 
    [**Compute3DCut**](#Compute3DCut)
  Computes the 3DCut on the selected products.
 
    [**Compute3DCutWithAReference**](#Compute3DCutWithAReference)
  Computes the 3DCut on the selected products, according to a reference product.
 
    [**GetCompute3DCut**](#GetCompute3DCut)
  Computes the 3DCut on the selected products (better signature).
 
    [**GetCompute3DCutWithAReference**](#GetCompute3DCutWithAReference)
  Computes the 3DCut on the selected products, according to a reference product
 (better signature).
 
    [**SetBox**](#SetBox)
  Sets the RELATIVE box used for the 3D cut computation.
 
    [**SetMatrix**](#SetMatrix)
  Sets the rotation AND translation matrix.
 
    [**SetOnBorders**](#SetOnBorders)
  Sets the behavior on borders.
 
    [**SetType**](#SetType)
  Sets the type of cut we're doing.
 
    [**ThreeDCutShapeName**](#ThreeDCutShapeName)
  Returns the name of the associated shape.

 ## Methods   

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the 3D cut.

   **Returns:** 
       ThreeDCutDocument: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the 3D cut.
 
     iReferenceProduct
      Product taken as a reference.

   **Returns:** 
       ThreeDCutDocument: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the 3D cut.

   **Returns:** 
       ThreeDCutDocument: Document containing the result.

   **Parameters:**

     GroupOfSelectedProducts
      The selected products on which you want to perform the 3D cut.
 
     iReferenceProduct
      Product taken as a reference.

   **Returns:** 
       ThreeDCutDocument: Document containing the result.

   **Parameters:**

     OriginX
      Origin coordinate (X)
 
     OriginY
      Origin coordinate (Y)
 
     OriginZ
      Origin coordinate (Z)
 
     VX
      Length of the box (along X)
 
     VY
      Length of the box (along Y)
 
     VZ
      Length of the box (along Z)

   **Parameters:**

     iComponents
      Components of the 4x4 matrix, placed in rows.

   **Parameters:**

     Type
      0 : We keep partially included triangles  

   1 : We keep entirely included triangles

   **Parameters:**

     Type
      0 : We keep the inner triangles  

   1 : We keep the outer triangles
