# SchComponent (Object)

***  Manage a schematic component.***  

---

 ## Method Index
 
    [**CreateComponentInst**](#CreateComponentInst)
  Create a component instance.
 
    [**CreateLocalReference**](#CreateLocalReference)
  Make a local component reference in another document by copying an 
 existing one in the current document.
 
    [**FlipConnected**](#FlipConnected)
  For component that is connected to another component or is inserted into
 a route.
 
    [**FlipHorizontal**](#FlipHorizontal)
  Mirror transform a component's image about the horizontal-axis centered
 at the local axis of the component.
 
    [**FlipOnLine**](#FlipOnLine)
  Mirror the graphical object of this component.
 
    [**FlipVertical**](#FlipVertical)
  Mirror transform a component's image about the vertical-axis centered
 at the local axis of the component.
 
    [**InsertIntoRouteWithInfo**](#InsertIntoRouteWithInfo)
  Insert a component into a route.
 
    [**IsAReference**](#IsAReference)
  Query whether the component is a reference (as opposed to an instance).
 
    [**IsInserted**](#IsInserted)
  Query whether the component is inserted into a route.
 
    [**OKToFlipConnected**](#OKToFlipConnected)
  Query whether it is OK to connect the component via next compatible connectors.
 
    [**OKToFlipHorizontal**](#OKToFlipHorizontal)
  Query whether it is OK to flip the component about the horizontal axis.
 
    [**OKToFlipOnLine**](#OKToFlipOnLine)
  Query whether it is OK to flip the component about the inserted route segment.
 
    [**OKToFlipVertical**](#OKToFlipVertical)
  Query whether it is OK to flip the component about vertical axis.
 
    [**OKToPlaceInSpace**](#OKToPlaceInSpace)
  Query whether the component can be placed in free space.
 
    [**OKToScale**](#OKToScale)
  Query whether it is OK to scale the component.
 
    [**OKToSlide**](#OKToSlide)
  Query whether the component can be slided.
 
    [**OKToUninsert**](#OKToUninsert)
  Query whether it is OK to uninsert the component.
 
    [**PlaceInSpace**](#PlaceInSpace)
  Place a component in space, unconnected to other objects.
 
    [**PlaceOnComponentWithInfo**](#PlaceOnComponentWithInfo)
  Place a component connected to another component.
 
    [**PlaceOnObject**](#PlaceOnObject)
  Place a component connected to another component or insert into a route.
 
    [**QueryConnectAbility**](#QueryConnectAbility)
  Find the Schematic component information for placement.
 
    [**Slide**](#Slide)
  Slide a component (applicable to inserted component only).
 
    [**Uninsert**](#Uninsert)
  Remove all connections of a component with a route.

 ## Methods   

   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the "Primary" graphical representation will be used.
 
     iDb6Axis
      X-axis of the local axis of the new instance
   Y-axis of the local axis of the new instance
   X-Y coordinates of the orgin of the new instance.
   This axis defines the orientation and location of the new instance
   in space.
   Optional (could be NULL). If provided, the instance will be
   and orientated as defined. Else (1.0,0.0,0.0,1.0,0.0,0.0) is used
 
     oNewComponent
      Interface pointer to the new component instance placed.

   Example:  


   **Parameters:**

     iDocumentToPutCopyIn
      Pointer to the document to make the copy in
 
     oSchComp
      Pointer to the copy.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation object.
   if NULL the first insert image found will be used.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.

   Example:  


   **Parameters:**

     iInsertInfo
      Pointer to an internal class which contains structured information
   of a component for placement. This is the **output** for 
   calling CATISchCompatible::GetBestFitInsertInfo.
 
     oNewComponent
      Interface pointer to the new component instance placed.
 
     oNewRoute
      Interface pointer to the new route instance, created when the component
   is inserted into the route

   Example:  


   **Parameters:**

     oBYes
      If TRUE, the component is a reference.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
 
     oBYes
      If TRUE, the component is currently inserted in a route.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.
 
     oBYes
      If TRUE, then it is OK to flip the component.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.
 
     oBYes
      If TRUE, then it is OK to flip the component.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.
 
     oBYes
      If TRUE, then it is OK to flip the component.
 
     oDb2LinePt
      Absolute X-Y coordinates of a point on the segment. 
 
     oDb2LineVec
      Absolute X-Y component vector along the segment. 

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.
 
     oBYes
      If TRUE, then it is OK to flip the component.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.
 
     oBYes
      If TRUE, the component can be slided.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first image found will be used.
 
     oBYes
      If TRUE, then it is OK to scale the component.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.
 
     oBYes
      If TRUE, the component can be slided.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.
 
     oBYes
      If TRUE, then it is OK to uninsert the component.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the "Primary" graphical representation will be used.
 
     iDb6Axis[6]
      X-axis of the local axis of the new instance
   Y-axis of the local axis of the new instance
   X-Y coordinates of the orgin of the new instance.
   This axis defines the orientation and location of the new instance
   in space.
 
     oNewComponent
      Interface pointer to the new component instance placed.

   Example:  


   **Parameters:**

     iPlaceInfo
      Pointer to an internal class which contains structured information
   of a component for placement. This is the **output** for 
   calling CATISchCompatible::GetBestFitPlaceInfo.
 
     oNewComponent
      Interface pointer to the new component instance placed.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the "Primary" graphical representation will be used.
 
     iDb6Axis[6]
      X-axis of the local axis of the new instance
   Y-axis of the local axis of the new instance
   X-Y coordinates of the orgin of the new instance.
   This axis defines the orientation and location of the new instance
   in space.
 
     iObjectToConnect
      Pointer to a component to connect the new instance to or a route object
   to insert new component into.
 
     oNewComponent
      Interface pointer to the new component instance placed.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the "Primary" graphical representation will be used.
 
     oPlaceInfo
      Pointer to an internal class which contains structured information
   of a component for placement. This is the **input** for 
   calling CATISchCompatible::IsComponentCompatible

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.
 
     iDb2PtToSlideTo[2]
      X-Y coordinates of the point to slide the component to.

   Example:  


   **Parameters:**

     iGRR
      Pointer to the component graphical representation.
   if NULL the first insert image found will be used.

   Example:  


---
