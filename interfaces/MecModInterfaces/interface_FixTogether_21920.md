# FixTogether (Object)

*** The object that manages a sequence of products or fixTogethers.***  

 It belongs to the  collection of a 
.
---

 ## Property Index
 
    [**FixTogethersCount**](#FixTogethersCount)
  Returns the number of FixTogether entities in the FixTogether.
 
    [**ProductsCount**](#ProductsCount)
  Returns the number of products fixed together in the FixTogether.

 ## Method Index
 
    [**AddFixTogether**](#AddFixTogether)
  Add a fixTogether to a FixTogether.
 
    [**AddProduct**](#AddProduct)
  Add a product to a FixTogether.
 
    [**GetFixTogether**](#GetFixTogether)
  Returns a FixTogether using its index or its name in the FixTogether.
 
    [**GetProduct**](#GetProduct)
  Returns a Product using its index or its name in the FixTogether.
 
    [**RemoveFixTogether**](#RemoveFixTogether)
  Removes a FixTogether from the FixTogether.
 
    [**RemoveProduct**](#RemoveProduct)
  Removes a Product from the FixTogether.

 ## Properties   

 **Example:**
 The following example retrieves in fixTogethersCount
 the number of FixTogethers of the myFixTogether FixTogether :


 **Example:**
 The following example retrieves in productsCount
 the number of products of the myFixTogether FixTogether :


 ## Methods   

 **Example:**
 
 The following example adds a FixTogether fixTogether
 in a FixTogether myFixTogether.


 **Example:**
 
 The following example adds a Product myProduct
 in a FixTogether.


   **Parameters:**

     iIndex
      The index or the name of the FixTogether to retrieve.
   As a numerics, this index is the rank of the FixTogether
   in the FixTogethers of the FixTogether.
   The index of the first FixTogether is 1, and
   the index of the last FixTogether is FixTogethersCount.
   As a string, it is the name you assigned to the FixTogether using
   the 

 property. 
   **Returns:** 
    The retrieved FixTogether **Example:**
 
 This example retrieves in thisFixTogether the fifth FixTogether
 and in thatFixTogether the FixTogether named myFixTogether in the 
 FixTogethers of the FixTogether.


   **Parameters:**

     iIndex
      The index or the name of the Product to retrieve.
   As a numerics, this index is the rank of the Product
   in the products of the FixTogether.
   The index of the first Product is 1, and
   the index of the last Product is ProductsCount.
   As a string, it is the name you assigned to the Product using
   the 

 property. 
   **Returns:** 
    The retrieved Product **Example:**
 
 This example retrieves in thisProduct the fifth Product
 and in thatProduct the Product named myProduct in the 
 products of the FixTogether.


   **Parameters:**

     iIndex
      The index or the name of the FixTogether to remove from the FixTogether.
   As a numerics, this index is the rank of the FixTogether
   in the FixTogethers of the FixTogether.
   The index of the first FixTogether is 1, and
   the index of the last FixTogether is FixTogethersCount.
   As a string, it is the name you assigned to the FixTogether using
   the 

 property. 
 
 **Example:**
 
 This example removes the last FixTogether of the FixTogether. 


   **Parameters:**

     iIndex
      The index or the name of the Product to remove from the FixTogether.
   As a numerics, this index is the rank of the Product
   in the products of the FixTogether.
   The index of the first Product is 1, and
   the index of the last Product is ProductsCount.
   As a string, it is the name you assigned to the FixTogether using
   the 

 property. 
 
 **Example:**
 
 This example removes the last Product of the FixTogether. 


---
