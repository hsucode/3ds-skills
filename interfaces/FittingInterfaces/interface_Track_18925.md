# Track (Object)

***   The interface to access a CATIATrack.***  

 **Role:** A CATIATrack (or track) object is an object to 
 define motion to various items (such as a product or a shuttle).  
 These tracks can be simulated which results in them to move along 
 the defined trajectory (with a set speed).---

 ## Property Index
 
    [**MoveMode**](#MoveMode)
   Returns or sets the track's movement mode.
 
    [**Speed**](#Speed)
  Returns or sets the track speed.

 ## Method Index
 
    [**GetMatrixAll**](#GetMatrixAll)
  GetMatrixAll
   Gets the base location of the track.
 
    [**Mirror**](#Mirror)
  Produces a "mirror image" of the track.
 
    [**Move**](#Move)
  Moves the track a certain position.

 ## Properties   

 **Example**
 
 This example sets the track speed to 17.54.


 ## Methods   

   **Parameters:**

     oMatrixAll
       An array of 12 doubles.  A 3 by 3 rotation matrix followed by 
   a position (x/y/z) vector, in millimeters.

   **Returns:** 
      S_OK if everything was succcessfull

   **Parameters:**

     iPoint
       A point on the plane that will be used to define the mirror.
 
     iNormal
       A normal to the plane that will be used to define the mirror.

   **Parameters:**

     iTransfo
       Specifies a relative amount to move the track.

---
