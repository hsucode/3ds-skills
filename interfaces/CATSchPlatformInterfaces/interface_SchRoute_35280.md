# SchRoute (Object)

***  Manage a schematic route data.***  

---

 ## Method Index
 
    [**AddPoints**](#AddPoints)
  Add a list of point to a route.
 
    [**Branch**](#Branch)
  Create a branch from this route.
 
    [**Break**](#Break)
  Break a route into 2 pieces.
 
    [**Compress**](#Compress)
  Compress a the defining points of a route, removing coincident points.
 
    [**Concatenate**](#Concatenate)
  Concatenate 2 routes into one.
 
    [**ConcatenateKeepRoute2**](#ConcatenateKeepRoute2)
  Concatenate 2 routes into one.
 
    [**GetExtremityCntrs**](#GetExtremityCntrs)
  Get extremity connectors of the route.
 
    [**GetPath**](#GetPath)
  Get the defining points of a route.
 
    [**OKToBranch**](#OKToBranch)
  Query whether it is OK to create a branch.
 
    [**OKToBreak**](#OKToBreak)
  Query whether it is OK to break.
 
    [**OKToConcatenate**](#OKToConcatenate)
  Query whether it is OK to concatenate.
 
    [**OKToModifyPoints**](#OKToModifyPoints)
  Query whether it is OK to modify (add or remove) the points.
 
    [**RemovePoints**](#RemovePoints)
  Remove points from route.
 
    [**ReshapeExtremity**](#ReshapeExtremity)
  Change the position of the extremity of the route.
 
    [**ReshapeExtremity2**](#ReshapeExtremity2)
  Change the position of the extremity of the route.
 
    [**SetPath**](#SetPath)
  Set the defining points of a route.

 ## Methods   

   **Parameters:**

     iGRR
      graphical primitive of the route to add points to
   (if NULL, assume there is only one graphical primitive)
 
     iLDbPtPathToAdd
      A list of X-Y coordinates of points to be added. 2 doubles per point.
 
     iAfterWhichPtNum
      The point number to add the points after. Use 0 to indicate adding
   before the first point.

   Example:  


   **Parameters:**

     iGRRMain
      graphical primitive of the "this" route to branch from
   (if NULL, assume there is only one graphical primitive)
 
     iSchBranchRoute
      The route to create a branch connection to (from this route)
 
     iSchBranchRouteCntr
      The extremity connector of the branch
 
     oBranchCntn
      The branch connection created
 
     oNewBranchCntr
      The new branch connector created on "this" route

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to be broken
   (if NULL, assume there is only one graphical primitive)
 
     iDb2Pt1
      X-Y coordinates of point 1 to break the route at (this point is
   **mandatory**).
 
     iDb2Pt2
      X-Y coordinates of point 2 to break the route at (this point is
   **optional**). If provided the points in between point 1 and this
   point will be eliminated. Point 1 is the last point of the shortened
   old route and point 2 is the first point of the new route. If this point
   is not provided (sends in a NULL). point 1 and point 2 are the same.
 
     oNewSchRoute
      The new Schematic route object

   Example:  


   **Parameters:**

     iSchRoute1Cntr
      Connector of this route
   to concatenate with the second route.
 
     iSchRoute2
      Second route to be concatenate to the first. iSchRoute2 will be deleted.
 
     iSchRoute2Cntr
      Connector of second route to concatenate with the first route.

   Example:  


   **Parameters:**

     iSchRoute1Cntr
      Connector of this route
   to concatenate with the second route.
 
     iSchRoute2
      Second route to be concatenate to the first. iSchRoute2 will be unchanged.
 
     iSchRoute2Cntr
      Connector of second route to concatenate with the first route.

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to query.
   (if NULL, assume there is only one graphical primitive)
 
     oRouteCntr1
      Route connector at first extremity
 
     oRouteCntr2
      Route connector at second extremity

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route get the path from
   (if NULL, assume there is only one graphical primitive)
 
     oLDbPtPath
      A list of X-Y coordinates of points. 2 doubles per point.

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to query.
   (if NULL, assume there is only one graphical primitive)
 
     iBranchClassType
      Class type of the branch to create.
 
     oBYes
      If TRUE, then it is OK to create a branch from a route

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to query.
   (if NULL, assume there is only one graphical primitive)
 
     oBYes
      If TRUE, then it is OK to break the route

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to query.
   (if NULL, assume there is only one graphical primitive)
 
     oBYes
      If TRUE, then it is OK to concatenate the route with another

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to query.
   (if NULL, assume there is only one graphical primitive).
 
     oBYes
      If TRUE, then it is OK to add or remove the points from the route

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to remove the points from
   (if NULL, assume there is only one graphical primitive)
 
     iNumOfPtsToRemove
      The number of points to be removed
 
     iAfterWhichPtNum
      The point number at which to start removing the point.  

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to reshape
   (if NULL, assume there is only one graphical primitive)
 
     iRouteCntr
      Route connector whose position is to be modified (CATISchAppConnector
   interface pointer).
 
     iDb2DeltaXY
      Delta X-Y coordinates of the extremity move

   Example:  


   **Parameters:**

     iERouteMode
      Routing mode.
 
     iGRR
      graphical primitive of the route to reshape
   (if NULL, assume there is only one graphical primitive)
 
     iRouteCntr
      Route connector whose position is to be modified (CATISchConnector
   interface pointer).
 
     iDb2PtToMoveCntrTo
      X-Y coordinates of the point to move the connector to.

   Example:  


   **Parameters:**

     iGRR
      graphical primitive of the route to set the path on
   (if NULL, assume there is only one graphical primitive)
 
     iLDbPtPath
      A list of X-Y coordinates of points to be set. 2 doubles per point.

   Example:  


---
