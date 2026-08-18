# ArrangementItemReservation (Object)

   Use this object to access the ArrangementItemReservation properties and
 methods.  

 ** Role: **
 Use this object to control the visualization mode, dimensions of the
 ArrangementItemReservation.---

 ## Property Index
 
    [**Height**](#Height)
  Returns or sets the height of the ArrangementItemReservation.
 
    [**VisuMode**](#VisuMode)
  Returns or set the Visualization Mode for the ArrangementItemReservation.
 
    [**XLength**](#XLength)
  Returns or sets the XLength of the ArrangementItemReservation.
 
    [**YLength**](#YLength)
  Returns or sets the YLength of the ArrangementItemReservation.

 ## Method Index
 
    [**GetDimension**](#GetDimension)
  Returns the Dimensions of the ArrangementItemReservation.
 
    [**GetTechnologicalObject**](#GetTechnologicalObject)
  Returns the applicative data whose type is the given parameter.
 
    [**SetDimension**](#SetDimension)
  Sets the Dimensions of the ArrangementItemReservation.

 ## Properties   

 **Example:**
 
 This example retrieves the Height of the objItemRes1 object.


 **Example:**
 
 This example Sets the Visualization Mode of the objItemRes1 object to
  CatArrangementItemReservationVisuModeBox .


 **Example:**
 
 This example retrieves the XLength of the objItemRes1 object.


 **Example:**
 
 This example retrieves the YLength of the objItemRes1 object.


 ## Methods   

   **Parameters:**

     ioItemResDimensions
      The output array initialized with the dimensions that make up the ArrangementItemReservation.
   The first three components represent the Minimum XCoord, YCoord and Z Coord while the 
   remaining three components represent the Maximum XCoord, YCoord and Z Coord respectively.

 **Example:**
 
 This example retrieves the coordinate dimensions of the objItemRes1
 object.


   **Parameters:**

     iApplicationType
      The type of applicative data searched.
 
     oApplicativeObj
      The matched applicative object. 

 **Example:**
 
 This example retrieves the desired applicative object from the objItemRes1 object.


   **Parameters:**

     iItemResDimensions
      The input array initialized with the dimensions that make up the ArrangementItemReservation.
   The first three components represent the Minimum XCoord, YCoord and Z Coord while the 
   remaining three components represent the Maximum XCoord, YCoord and Z Coord respectively.

 **Example:**
 
 This example sets the coordinate dimensions of the objItemRes1
 object.


---
