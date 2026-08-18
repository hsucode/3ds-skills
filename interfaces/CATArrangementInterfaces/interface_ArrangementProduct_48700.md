# ArrangementProduct (Object)

***   Use this object as a factory for Arrangement collection objects.***  

 **Role:**
 Use this interface to get access to the Arrangement 
 collections (Areas, Rectangles, ItemReservations, Runs, Pathways, Boundaries) aggregated a given Product.---

 ## Property Index
 
    [**ArrangementAreas**](#ArrangementAreas)
  Returns the collection of ArrangementAreas under the current ArrangementProduct.
 
    [**ArrangementBoundaries**](#ArrangementBoundaries)
  Returns the collection of ArrangementBoundaries under the current ArrangementProduct.
 
    [**ArrangementItemReservations**](#ArrangementItemReservations)
  Returns the collection of ArrangementItemReservations under the current ArrangementProduct.
 
    [**ArrangementPathways**](#ArrangementPathways)
  Returns the collection of ArrangementPathways under the current ArrangementProduct.
 
    [**ArrangementRectangles**](#ArrangementRectangles)
  Returns the collection of ArrangementRectangles under the current ArrangementProduct.
 
    [**ArrangementRuns**](#ArrangementRuns)
  Returns the collection of ArrangementRuns under the current ArrangementProduct.
 
    [**Type**](#Type)
  Returns the Type of the ArrangementProduct in the form of a String.

 ## Method Index
 
    [**GetTechnologicalObject**](#GetTechnologicalObject)
  Returns the product's applicative data which type is the given parameter.
 
    [**SetArrangementNomenclature**](#SetArrangementNomenclature)
  Sets the nomenclature of the ArrangementProduct.
 
    [**SetAutoName**](#SetAutoName)
  Causes the name of the ArrangementProduct automatically.

 ## Properties   

 **Example:**
 
 This example retrieves the ArrangementAreas collection, oArrAreas , for the objArrProd1
 ArrangementProduct object.


 **Example:**
 
 This example retrieves the ArrangementBoundaries collection, oArrBoundaries , for the objArrProd1
 ArrangementProduct object.


 **Example:**
 
 This example retrieves the ArrangementItemReservations collection, oArrItemReservations , for the objArrProd1
 ArrangementProduct object.


 **Example:**
 
 This example retrieves the ArrangementPathways collection, oArrPathways , for the objArrProd1
 ArrangementProduct object.


 **Example:**
 
 This example retrieves the ArrangementRectangles collection, oArrRectangles , for the objArrProd1
 ArrangementProduct object.


 **Example:**
 
 This example retrieves the ArrangementRuns collection, oArrRuns , for the objArrProd1
 ArrangementProduct object.


 **Example:**
 
 This example retrieves the type information as a string for the objArrProd1
 ArrangementProduct object.


 ## Methods   

   **Parameters:**

     iApplicationType
      The type of applicative data searched.
 
     oApplicativeObj
      The matched applicative object. 

 **Example:**
 
 This example retrieves the desired applicative object from the objArrProd1 object.


   **Returns:** 
      An HRESULT value.
   **Legal values**:
   
     S_OK
     operation is successful
     E_FAIL
     operation failed

 **Example:**
 
 This example sets the ArrangementNomenclature for objArrProd1
 ArrangementProduct object.


   **Returns:** 
      An HRESULT value.
   **Legal values**:
   
     S_OK
     operation is successful
     E_FAIL
     operation failed

 **Example:**
 
 This example shows how the automatic naming of the objArrProd1
 ArrangementProduct object can be done.


---
