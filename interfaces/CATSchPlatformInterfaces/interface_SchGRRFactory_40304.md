# SchGRRFactory (Object)

***  Factory to create graphical representations of schematic objects.***  

---

 ## Method Index
 
    [**CreateGRRCntr**](#CreateGRRCntr)
  Create the graphical representation of a Schematic Connector.
 
    [**CreateGRRGroup**](#CreateGRRGroup)
  Create the graphical representation of a Schematic Group.
 
    [**CreateGRRRoute**](#CreateGRRRoute)
  Create the graphical representation of a Schematic Route.
 
    [**CreateGRRRouteEllipse**](#CreateGRRRouteEllipse)
  Create the graphical representation of a Schematic Route Ellipse.
 
    [**CreateGRRZone**](#CreateGRRZone)
  Create the graphical representation of a Schematic Zone.

 ## Methods   

   **Parameters:**

     oGRRCntr
      The graphical representation of the connector 

   Example:  


   **Parameters:**

     iLPrimitives
      A list of 2D drafting detail pointers 
   Members are CATI2DDetail interface poiners.
 
     oGRRGroup
      The graphical representation of the Group

   Example:  


   **Parameters:**

     iLDbPtPath
      A list of X-Y coordinates of points defining the Route. 
   2 doubles per point.
 
     oGRRRoute
      The graphical representation of the Route 

   Example:  


   **Parameters:**

     iDbXYSeedPt
      X-Y coordinate of the seed point for the ellipse.  If NULL,
   the seed point will not be set.
 
     oGRRRouteEllipse
      The graphical representation of the Route Ellipse

   Example:  


   **Parameters:**

     iLPrimitives
      A list of 2D drafting object pointers defining the zone boundaries.
 
     oGRRZone
      The graphical representation of the Zone

   Example:  


---
