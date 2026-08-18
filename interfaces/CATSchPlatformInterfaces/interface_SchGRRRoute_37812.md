# SchGRRRoute (Object)

***  Manage the graphical representations of a schematic route.***  

---

 ## Method Index
 
    [**AddPoints**](#AddPoints)
  Add a list of point to a route.
 
    [**Break**](#Break)
  Break a route graphic into 2 pieces.
 
    [**Compress**](#Compress)
  Compress a the defining points of a route graphic, removing coincident points.
 
    [**Compress2**](#Compress2)
  Compress the defining points of a route graphic, removing coincident points.
 
    [**Concatenate**](#Concatenate)
  Concatenate 2 route graphic objects into one.
 
    [**ConcatenateKeepGRR2**](#ConcatenateKeepGRR2)
  Concatenate 2 route graphic objects into one.
 
    [**CreateRouteSymbol**](#CreateRouteSymbol)
  Place a symbol on the route.
 
    [**GetEndPoint**](#GetEndPoint)
  Get the end point of the route graphic.
 
    [**GetPath**](#GetPath)
  Get the defining points of a route graphic.
 
    [**GetStartPoint**](#GetStartPoint)
  Get the start point of the route graphic.
 
    [**ListRouteSymbols**](#ListRouteSymbols)
  List route symbols on the route.
 
    [**RemovePoints**](#RemovePoints)
  Remove points from route graphic.
 
    [**SetEndPoint**](#SetEndPoint)
  Set the end point of the route graphic.
 
    [**SetPath**](#SetPath)
  Set the defining points of a route graphic.
 
    [**SetPath2**](#SetPath2)
  Set the defining points of a route graphic.
 
    [**SetPath3**](#SetPath3)
  Set the defining points of a route graphic.
 
    [**SetStartPoint**](#SetStartPoint)
  Set the start point of the route graphic.

 ## Methods   

   **Parameters:**

     iLDbPtPathToAdd
      A list of X-Y coordinates of the points to be added. 
   2 doubles per point.
 
     iAfterWhichPtNum
      The point number to add the points after. Use 0 to indicate adding
   before the first point.

   Example:  


   **Parameters:**

     iDb2Pt1
      X-Y coordinates of point 1 to break the route at (this point is
   **mandatory**).
 
     iDb2Pt2
      X-Y coordinates of point 2 to break the route at (this point is
   **optional**). If provided the points in between point 1 and this
   point will be eliminated. Point 1 is the last point of the shortened
   old route and point 2 is the first point of the new route. If this point
   is not provided (i.e. sends in a NULL). point 1 and point 2 are the same.
 
     oNewGRRRoute
      The new line string graphic created (CATISchGRRRoute interface pointer)

   Example:  


   **Parameters:**

     iUnsetGaps
      Whether to unset gaps (in all the effected routes: this route and
   other routes intersecting it) or not
        = SchUnsetGapsOn   : unset gaps
        = SchUnsetGapsOff  : don't unset gaps

   Example:  


   **Parameters:**

     iWhichEnd1
      =1 at start point; =2 at end point
 
     iGRRRoute2
      Second route graphic object (CATISchGRRRoute interface pointer)
   to be concatenated to the first. This route graphic will be deleted.
 
     iWhichEnd2
      =1 at start point; =2 at end point

   Example:  


   **Parameters:**

     iWhichEnd1
      =1 at start point; =2 at end point
 
     iGRRRoute2
      Second route graphic object (CATISchGRRRoute interface pointer)
   to be concatenated to the first. This route graphic will be unchanged.
 
     iWhichEnd2
      =1 at start point; =2 at end point

   Example:  


   **Parameters:**

     iSegNum
      The route segment number to place the symbol on.
 
     iSegParm
      The parameter along the segment used to place the symbol on (0.<=iSegParm<=1.).
 
     iGRRSymbol
      The graphical primitive (detail) to be used for the symbol.
 
     oRouteSymbol
      The created route symbol (ditto).

   Example:  


   **Parameters:**

     oDb2EndPt
      X-Y coordinates of the end point of the route graphic object.

   Example:  


   **Parameters:**

     oLDbPtPath
      A list of X-Y coordinates of the points. 2 doubles per point.

   Example:  


   **Parameters:**

     oDb2StartPt
      X-Y coordinates of the start point of the route graphic object.

   Example:  


   **Parameters:**

     oLRouteSymbol
      A list of route symbols.
   (members are CATIASchRouteSymbol objects).

   Example:  


   **Parameters:**

     iNumOfPtsToRemove
      The number of points to be removed
 
     iAfterWhichPtNum
      The point number at which to start removing the point.  

   Example:  


   **Parameters:**

     iDb2EndPt
      X-Y coordinates of the end point of the route graphic object to be set.

   Example:  


   **Parameters:**

     iLDbPtPath
      A list of X-Y coordinates of the points to be set. 2 doubles per point.
 
     iCompress
       Whether to compress the route (i.e., remove duplicate pts, colinear
   segments, etc.) or not
        = SchCompressOn   : compress
        = SchCompressOff  : don't compress

   Example:  


   **Parameters:**

     iLDbPtPath
      A list of X-Y coordinates of the points to be set. 2 doubles per point.
 
     iCompress
       Whether to compress the route (i.e., remove duplicate pts, colinear
   segments, etc.) or not
        = SchCompressOn   : compress
        = SchCompressOff  : don't compress
 
     iUnsetGaps
      Whether to unset gaps (in all the effected routes: this route and
   other routes intersecting it) or not
        = SchUnsetGapsOn   : unset gaps
        = SchUnsetGapsOff  : don't unset gaps

   Example:  


   **Parameters:**

     iLDb2PtPath
      A list of X-Y coordinates of the points to be set. 2 doubles per point.
 
     iCompress
       Whether to compress the route (i.e., remove duplicate pts, colinear
   segments, etc.) or not
        = catSchIDLCompressOn   : compress
        = catSchIDLCompressOff  : don't compress
 
     iUnsetGaps
      Whether to unset gaps (in all the effected routes: this route and
   other routes intersecting it) or not
        = catSchIDLUnsetGapsOn   : unset gaps
        = catSchIDLUnsetGapsOff  : don't unset gaps
 
     iRouteSymbolUpdate
      Whether to update route symbols' positions
        = catSchIDLSymbolUpdateOff  : don't update route symbols
        = catSchIDLSymbolUpdateOn   : update route symbols

   Example:  


   **Parameters:**

     iDb2StartPt
      X-Y coordinates of the start point of the route graphic object to be set.

   Example:  


---
