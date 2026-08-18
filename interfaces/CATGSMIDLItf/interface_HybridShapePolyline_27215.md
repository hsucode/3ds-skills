# HybridShapePolyline (Object)

*** Represents the hybrid shape polyline curve object.***  

 **Role**: To access or set the data of the hybrid shape polyline object.
 This data includes:
 
 - Elements
 - Radius
 - Closure
 
 Use the  object to create a HybridShapePolyline object.
---

 ## Property Index
 
    [**Closure**](#Closure)
  Returns or sets the flag to decide closure of the polyline.
 
    [**NumberOfElements**](#NumberOfElements)
  Returns the number of elements of the polyline.

 ## Method Index
 
    [**GetElement**](#GetElement)
  Returns the element of the polyline.
 
    [**InsertElement**](#InsertElement)
  Inserts the element at a specified position in the polyline.
 
    [**RemoveElement**](#RemoveElement)
  Removes the element at a specified position in the polyline.
 
    [**ReplaceElement**](#ReplaceElement)
  Replaces the element at a specified position in the polyline.
 
    [**SetRadius**](#SetRadius)
  Sets the radius at specified position of the polyline.

 ## Properties   

   **Parameters:**

     Closure
    (For get_Closure)     Returns  or sets the closure property
 
 **Example**:
 
 This example retrieves the closure property of the polyline
 of the `HybShpPolyline` hybrid shape polyline.


   **Parameters:**

     NumberOfElements
        Number of elements in the polyline.
 
 **Example**:
 
 This example retrieves the number of elements in the polyline
 of the `HybShpPolyline` hybrid shape polyline.


 ## Methods   

   **Parameters:**

     iPosition
        Position at which the element is to be retrieved.
   
     oElement
        Reference to the element.
   
     ioRadius
        Length to the radius.
 
 **Example**:
 
 This example retrieves the element and radius of the polyline
 at specified position of the `HybShpPolyline` hybrid shape polyline.


   **Parameters:**

     iPoint
         Reference of the point object to be inserted.
   
     iPosition
        Position at which the element should be inserted.
 
 **Example**:
 
 This example inserts the element in the polyline
 of the `HybShpPolyline` hybrid shape polyline.


   **Parameters:**

     iPosition
         Position from which the element should be should be removed.
 
 **Example**:
 
 This example removes the element in the polyline
 of the `HybShpPolyline` hybrid shape polyline.


   **Parameters:**

     iPoint
         Reference of the point object that will replace the old element.
   
     iPosition
        Position at which the element should be inserted.
 
 **Example**:
 
 This example replaces the element in the polyline
 of the `HybShpPolyline` hybrid shape polyline.


   **Parameters:**

     iPosition
        Position at which radius should be set 
   
     iRadius
         Value of the radius to be set.
 
 **Example**:
 
 This example sets the radius at the specific position of the polyline
 of the `HybShpPolyline` hybrid shape polyline.


---
