# SchAppComponent (Object)

***  Represents an application component object.***  

---

 ## Method Index
 
    [**AppCreateComponentInst**](#AppCreateComponentInst)
  Create a component instance.
 
    [**AppCreateLocalReference**](#AppCreateLocalReference)
  Create Local Reference object.
 
    [**AppGetDefaultGRRName**](#AppGetDefaultGRRName)
  Get the default graphical representation names
 of an application component.
 
    [**AppListGRRNames**](#AppListGRRNames)
  Find all the valid graphical representation names
 of an application component.
 
    [**AppOKToFlipConnected**](#AppOKToFlipConnected)
  Query whether it is OK to reconnect a component to
 a different compatible configuration.
 
    [**AppOKToFlipHorizontal**](#AppOKToFlipHorizontal)
  Query whether it is OK to flip the application component about Y.
 
    [**AppOKToFlipOnLine**](#AppOKToFlipOnLine)
  Query whether it is OK to flip a component about
 its inserted line.
 
    [**AppOKToFlipVertical**](#AppOKToFlipVertical)
  Query whether it is OK to flip the application component about X.
 
    [**AppOKToPlaceInSpace**](#AppOKToPlaceInSpace)
  Query whether the application component can be placed in free space.
 
    [**AppOKToScale**](#AppOKToScale)
  Query whether it is OK to scale the application component.
 
    [**AppOKToSlide**](#AppOKToSlide)
  Query whether the application component can be slided.
 
    [**AppOKToUninsert**](#AppOKToUninsert)
  Query whether it is OK to uninsert the application component.
 
    [**AppPostFlipConnectedProcess**](#AppPostFlipConnectedProcess)
  Post process after reconnecting a component to
 a different compatible configuration.
 
    [**AppPostFlipHorizontalProcess**](#AppPostFlipHorizontalProcess)
  Post process after flipping a component in "x".
 
    [**AppPostFlipOnLineProcess**](#AppPostFlipOnLineProcess)
  Post process after flipping an inserted component
 about the inserted line segment of the route.
 
    [**AppPostFlipVerticalProcess**](#AppPostFlipVerticalProcess)
  Post process after flipping a component in "y".
 
    [**AppPostPlaceProcess**](#AppPostPlaceProcess)
  Post process after placing an application component instance.
 
    [**AppPostSlideProcess**](#AppPostSlideProcess)
  Post process after sliding a component.
 
    [**AppPostSwitchGraphicProcess**](#AppPostSwitchGraphicProcess)
  Post process after switching a component's graphic representation.
 
    [**AppPostUninsertProcess**](#AppPostUninsertProcess)
  Post process after uninserting a component, disconnecting
 it from a route.

 ## Methods   

   **Parameters:**

     oNewAppCompInst
      Interface pointer (CATISchAppComponent) to the new **application**
   component instance placed.

   Example:  


   **Parameters:**

     iDocToCopyTo
      Pointer to a document to copy the reference to,
 
     oNewAppCompRef
      Interface pointer (CATISchAppComponent) to the new **application**
   component Reference copied.

   Example:  


   **Parameters:**

     oGRRDefaultName
      The default name to be used for the graphical representation
   of a component

   Example:  


   **Parameters:**

     oLGRRNames
      A list of all the valid graphical representation names
   with this connector for connections.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to flip the component.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to flip the component.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to flip the component.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to flip the component.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, the component can be slided.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to scale the component.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, the component can be slided.

   Example:  


   **Parameters:**

     oBYes
      If TRUE, then it is OK to uninsert the component.

   Example:  


   **Parameters:**

     iNewCompInst
      The newly placed component instance
   (CATISchComponent interface pointer).
 
     iCntbleConnectedTo
      The connectable that the placed component is connected to or 
   placed onto

   Example:  


   **Parameters:**

     iOldAppRoute1
      One of the route that was connected 
   to one connector of the inserted
   component before the operation.
 
     iOldAppRoute2
      The other route 
   that was connected to the other connector 
   of the inserted component before the operation.
   This would be NULL if the component was connected at extremity.
 
     iNewAppRoute
      The new route 
   created after the operation. 
   This would be NULL if the component was connected at extremity.

   Example:  


---
