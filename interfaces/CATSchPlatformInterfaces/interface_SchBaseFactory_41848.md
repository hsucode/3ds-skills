# SchBaseFactory (Object)

***  Factory to create basic schematic objects.***  

---

 ## Method Index
 
    [**CreateNetwork**](#CreateNetwork)
  Create schematic networks for query.
 
    [**CreateRouteAndConnectToObjects**](#CreateRouteAndConnectToObjects)
  Create a route and connect its extremity connectors to input objects.
 
    [**CreateSchCompGroup**](#CreateSchCompGroup)
  Create a Schematic Component Group object.
 
    [**CreateSchComponent**](#CreateSchComponent)
  Create a Schematic Component reference.
 
    [**CreateSchRouteByPoints**](#CreateSchRouteByPoints)
  Create a Schematic Route object with a list of points.
 
    [**CreateSchRouteByPrim**](#CreateSchRouteByPrim)
  Create a Schematic Route object with primitives.
 
    [**CreateSchZone**](#CreateSchZone)
  Create a Schematic Zone object.
 
    [**DeleteObject**](#DeleteObject)
  Delete a schematic object.

 ## Methods   

   **Parameters:**

     iLCntbl
      A list of related objects that belong to the network (CATISchAppConnectable pointers). 
   These objects do not need to be connected.
   This method will do the analysis and returns the network(s) containing these objects.
 
     iLCntbl
      A list of graphical images interface (CATISchGRR) pointers. Each member corresponds
   to the members in iLCntbl.
 
     oNetwork
    [out, IUnknown#Release]   Pointer to the network analysis interface pointers.

   Example:  


   **Parameters:**

     iAppRoute
      Application route (at least a feature)
 
     iCntrCompFrom
      Pointer to component connector to connect starting end of the route to
   If NULL, no connection is made at this end.
 
     iCntrCompTo
      Pointer to component connector to connect end of the route to
   If NULL, no connection is made at this end.
 
     iGRRCompFrom
      Pointer to first component graphical image, if NULL, the PRIMARY image 
   associated with component will be used
 
     iGRRCompTo
      Pointer to second component graphical image, if NULL, the PRIMARY image 
   associated with component will be used
 
     iLDb2PtPath
      A list of X-Y coordinates of points to be used for the route image. 
   2 doubles per point. Not used if iERouteMode=SchRouteMode_AroundObject
   input a NULL for this case
 
     iERouteMode
      Route mode to use. Only used when iLDb2PtPath is NULL.
 
     oSchRoute
      Pointer to the new route 

   Example:  


   **Parameters:**

     iAppGroup
      Application group object (at least a feature)
   Optional, it could be NULL. If NULL, one will be created by the platform
 
     iLGRR
      A list of graphical representation. Optional, it could be NULL.
 
     iLMembers
      A list of initial members. Optional, it could be NULL.
 
     oSchGroup
      Pointer to the new group.

   Example:  


   **Parameters:**

     iAppComponentRef
      Application component reference (at least a feature)
 
     iLGRR
      A list of graphical representations.
 
     oSchComp
      Pointer to the new component.

   Example:  


   **Parameters:**

     iAppRoute
      Application route (at least a feature)
 
     iLDbPt
      A list of X-Y coordinates of points. 2 doubles per point.
 
     oSchRoute
      Pointer to the new route

   Example:  


   **Parameters:**

     iAppRoute
      Application route (at least a feature)
 
     iLGRR
      A list of graphical primitives.
   pointer).
 
     oSchRoute
      Pointer to the new route

   Example:  


   **Parameters:**

     iAppZone
      Application zone object (at least a feature)
 
     iLGRR
      A list of graphical representation.
 
     oSchZone
      Pointer to the new zone.

   Example:  


   **Parameters:**

     iObject
      interface pointer to the object to be deleted 

   Example:  


---
