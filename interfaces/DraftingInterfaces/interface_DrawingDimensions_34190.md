# DrawingDimensions (Object)

   A collection of all the drawing dimensions currently managed by a
 drawing view of drawing sheet in a drawing document.  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a drawing dimension and adds it to the DrawingDimensions collection.
 
    [**Add2**](#Add2)
  Creates a drawing dimension along a direction and adds it to the DrawingDimensions collection.
 
    [**Item**](#Item)
  Returns a drawing dimension using its index or its name from the DrawingDimensions collection.
 
    [**Remove**](#Remove)
  Removes a drawing dimension from the DrawingDimensions collection.

 ## Methods   

   **Parameters:**

     iTypeDim
      Dimension type
 
     iGeomElem
      Parent geometrical element(s) of dimension
 
     iPtCoordElem
      Array of pointers on the selection points of each element of iGeomElem
 
     iLineRep
      Basic representation mode 

   **Returns:** 
    The created drawing dimension 
 
 **Example:**
 
 The following example creates a drawing angle dimension between two lines
 and a partial curvilinear length dimension on an ellipse
 and retrieved in MyDimension1 and MyDimension2 in the 
 drawing view collection of the MyView drawing view.
 This view belongs to the drawing view collection of the drawing sheet


   **Parameters:**

     iTypeDim
      Dimension type (available types : catDimDistance, catDimLength, catDimRadiusTangent and catDimDiameterTangent)
 
     iGeomElem
      Parent geometorical element(s) of dimension
 
     iPtCoordElem
      Array of pointers on the selection points of each element of iGeomElem
 
     iLDCRefElem
    	  Reference geometrical element for the direction of the dimension line
   .iLDCRefElem can be null: in this case, the view is the reference element
 
     iLDCRefAngle
   	  Angle between the reference element and the direction of the dimension line 

   **Returns:** 
    The created drawing dimension (The property CATDimLineRep of the dimension line of the created dimension is set to catDimUserDefined) 
 
 **Example:**
 
 The following example creates a drawing distance dimension between two points along the direction of a line
 and retrieved in MyDimension in the drawing view collection
 of the MyView drawing view.
 This view belongs to the drawing view collection of the drawing sheet


   **Parameters:**

     iIndex
      The index or the name of the drawing dimension to retrieve from
   the collection of drawing dimensions.
   As a numerics, this index is the rank of the drawing dimension
   in the collection.
   The index of the first drawing dimension in the collection is 1, and
   the index of the last drawing dimension is Count.
   As a string, it is the name you assigned to the drawing dimension using
   the 

 property or when creating it using   the 
 method. 
   **Returns:** 
    The retrieved drawing dimension 
   Example:  


   **Parameters:**

     iIndex
      The index of the drawing dimension to remove from
   the collection of drawing dimensions.
   As a numerics, this index is the rank of the drawing dimension
   in the collection.
   The index of the first drawing dimension in the collection is 1, and
   the index of the last drawing dimension is Count.

 **Example:**
 
 The following example removes the third drawing dimension 
 in the drawing dimension collection of the active view
 of the active document, supposed to be a drawing document.


---
