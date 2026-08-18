# PlaceActivity (Object)

*** The object that represents an PlaceActivity.***  

---

 ## Method Index
 
    [**AddPlacedMfgAssembly**](#AddPlacedMfgAssembly)
   Adds a Manufacturing Assembly to the List of placed Items
 
    [**AddPlacedProduct**](#AddPlacedProduct)
   Adds a product to the List of placed Items
 
    [**GetOffset**](#GetOffset)
  This method gets the relative offset List for placing the product

    [**GetPlacedProducts**](#GetPlacedProducts)
  Returns or Sets Placed Products
 
    [**RemovePlacedMfgAssembly**](#RemovePlacedMfgAssembly)
    Removes a Manufacturing Assembly from the list of placed items
 
    [**RemovePlacedProduct**](#RemovePlacedProduct)
    Removes a product from the list of placed items
 
    [**SetOffset**](#SetOffset)
  This method sets the relative offsets for placing the product

    [**SetPickAct**](#SetPickAct)
  Sets or append a link to a Pick activity
 
    [**SetPlacedProducts**](#SetPlacedProducts)
 
 ## Methods   

   **Parameters:**

     oOffsetTrans
    list of Offsets between EndEff and Product at time of placing
 first 12 values reprsent 1st offset, next 12, 2nd offset and so on..
 The offset matrix is intrepreted as follows:
 The first 9 entries correspond to the rotation matrix and the  
 next 3 entries correspond to the position vector The first 9 entries are interpreted row wise for the matrix 
 shown below

   **Parameters:**

     oOffsetTransList
    list of Offsets between EndEffs and Products at time of placing
 first 12 values represnt 1st offset, next 12, 2nd offset and so on..
 The offset matrix is intrepreted as follows:
 The first 9 entries correspond to the rotation matrix and the  
 next 3 entries correspond to the position vector
