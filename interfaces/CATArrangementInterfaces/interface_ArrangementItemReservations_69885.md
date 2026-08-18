# ArrangementItemReservations (Object)

***   A collection object for ArrangementItemReservation objects.***  

 ** Role: ** Use this collection object to manage (create, retrieve and remove) ArrangementItemReservation objects.---

 ## Method Index
 
    [**AddItemReservation**](#AddItemReservation)
  Creates an ArrangementItemReservation and adds it to the collection.
 
    [**Item**](#Item)
  Returns the specified ArrangementItemReservation item of the collection.
 
    [**Remove**](#Remove)
  Removes the specified ArrangementItemReservation object from the collection.

 ## Methods   

   **Parameters:**

     iRelAxis
      Relative Axis to be considered.
 
     iPosition
      Position information for the ItemReservation (rotation and location).
 
     iXMin
      Minium X Coordinate of the bounding box on the Item Reservation.
 
     iYMin
      Minium Y Coordinate of the bounding box on the Item Reservation.
 
     iZMin
      Minium Z Coordinate of the bounding box on the Item Reservation.
 
     iXMax
      Maximum X Coordinate of the bounding box on the Item Reservation.
 
     iYMax
      Maximum Y Coordinate of the bounding box on the Item Reservation.
 
     iZMax
      Maximum Z Coordinate of the bounding box on the Item Reservation.

   **Returns:** 
      Returns the newly created ArrangementItemReservation object and adds it to the collection.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementItemReservation to retrieve from this collection.
   
    To retrieve a specific object by number, use the rank of the ArrangementItemReservation in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To retrieve a specific ArrangementItemReservation by name, use name that you assigned using
   the 

 property. 
   **Returns:** 
       The retrieved ArrangementItemReservation object.

   **Parameters:**

     iIndex
      The index or the name of the ArrangementItemReservation to remove from this collection.
   
    To remove a specific object by number, use the rank of the ArrangementItemReservation in that collection.
   
   Note that the index of the first element in the collection is 1, and
   the index of the last  element is Count.
   
   To remove a specific ArrangementItemReservation by name, use name that you assigned using
   the 

 property.

---
