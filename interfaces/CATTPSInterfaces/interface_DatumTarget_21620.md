# DatumTarget (Object)

*** Interface for Datum Target TPS (datum entity).***  

 TPS for Technological Product Specifications.---

 ## Property Index
 
    [**Datum**](#Datum)
  Retrieves simple datum, the target belongs to.
 
    [**Label**](#Label)
  Retrieves Label.

 ## Method Index
 
    [**GetAreaForm**](#GetAreaForm)
  Gets the form of the target area.
 
    [**GetCircularAreaSize**](#GetCircularAreaSize)
  Gets the size of the circular area.
 
    [**GetMovableDirectionTTRS**](#GetMovableDirectionTTRS)
  Gets the movable Direction TTRS.
 
    [**GetRectangularAreaSize**](#GetRectangularAreaSize)
  Gets the size of the rectangular area.
 
    [**SetAreaForm**](#SetAreaForm)
  Sets the form of the target area.
 
    [**SetCircularAreaSize**](#SetCircularAreaSize)
  Sets the size of the circular area.
 
    [**SetMovableDirectionTTRS**](#SetMovableDirectionTTRS)
  Sets the movable Direction TTRS.
 
    [**SetRectangularAreaSize**](#SetRectangularAreaSize)
  Sets the size of the rectangular area.

 ## Properties   

 ## Methods   

   **Parameters:**

     oAreaForm
      Form of the target area.
   Legal values are:-
   Point,
   Circular,
   Rectangular.

   **Returns:** 
    HRESULT   S_OK:- the Area Form has been correctly retrieved.
   E_FAIL or E_NOIMPL : Area Form cannot be retrieved.

   **Parameters:**

     oAreaSize
      Size of the Circular target area.

   **Returns:** 
    HRESULT   S_OK:- the Area Size has been correctly retrieved.
   E_FAIL or E_NOIMPL : Area Size cannot be retrieved.

   **Parameters:**

     ospDirectionTTRS
      Movable Direction TTRS

   **Returns:** 
    HRESULT   S_OK:- the movable direction has been correctly retrieved.
   E_FAIL or E_NOIMPL : movable direction cannot be retrieved.

   **Parameters:**

     oLength
      Length of the Rectangular target area.
  
     oWidth
      Width of the Rectangular target area.

   **Returns:** 
    HRESULT   S_OK:- the Area Size has been correctly retrieved.
   E_FAIL or E_NOIMPL : Area Size cannot be retrieved.

   **Parameters:**

     iAreaForm
      Form of the target area.
   Legal values are:-
   Point,
   Circular,
   Rectangular.

   **Returns:** 
    HRESULT   S_OK:- the Area Form has been correctly set.
   E_FAIL or E_NOIMPL : Area Form cannot be set.

   **Parameters:**

     iAreaSize
      Size of the Circular target area.

   **Returns:** 
    HRESULT   S_OK:- the Area Size has been correctly set.
   E_FAIL or E_NOIMPL : Area Size cannot be set.

   **Parameters:**

     ispDirectionTTRS
      Movable Direction TTRS
  If the ipDirectionTTRS is NULL_var, the 
   direction TTRS inside the model is removed.

   **Returns:** 
    HRESULT   S_OK:- the movable direction has been correctly set.
   E_FAIL or E_NOIMPL : movable direction cannot be set.

   **Parameters:**

     iLength
      Length of the Rectangular target area.
  
     iWidth
      Width of the Rectangular target area.

   **Returns:** 
    HRESULT   S_OK:- the Area Size has been correctly set.
   E_FAIL or E_NOIMPL : Area Size cannot be set.

---
