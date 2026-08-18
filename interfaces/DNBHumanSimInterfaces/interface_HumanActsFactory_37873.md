# HumanActsFactory (Object)

*** The object that represents the Human Activity Factory.***  

 Following activity types could be created using the HumanActivity Factory.
 
    - MoveToPostureActivity
    - WalkActivity (Forward/Backward/SideStep)
    - AutoWalkActivity
    - PickActivity
    - PlaceActivity
    - CollisionFreeWalkActivity(Forward and Backward)
    - HumanActivityGroup
    - HumanCallTaskActivity
 
---

 ## Method Index
 
    [**CreateAutoWalk**](#CreateAutoWalk)
  Returns newly created AutoWalkActivity.
 
    [**CreateCollisionFreeWalkBwdOnArrArea**](#CreateCollisionFreeWalkBwdOnArrArea)
  Returns newly created Collision free Walk Backward Activity on Arrangement Area.
 
    [**CreateCollisionFreeWalkBwdOnPlane**](#CreateCollisionFreeWalkBwdOnPlane)
  Returns newly created Collision free Walk Backward Activity.
 
    [**CreateCollisionFreeWalkFwdOnArrArea**](#CreateCollisionFreeWalkFwdOnArrArea)
  Returns newly created Collision free Walk Forward Activity.
 
    [**CreateCollisionFreeWalkFwdOnPlane**](#CreateCollisionFreeWalkFwdOnPlane)
  Returns newly created Collision free Walk Forward Activity

    [**CreateHumanActivityGroup**](#CreateHumanActivityGroup)
  Returns newly created HumanActivityGroupActivity.
 
    [**CreateHumanCallTask**](#CreateHumanCallTask)
  Returns newly created HumanCallTask.
 
    [**CreateMoveToPosture**](#CreateMoveToPosture)
  Returns newly created MoveToPostureActivity.
 
    [**CreatePick**](#CreatePick)
  Returns newly created Pick Activity.
 
    [**CreatePlace**](#CreatePlace)
  Returns newly created Place Activity.
 
    [**CreateSideStepOnArrArea**](#CreateSideStepOnArrArea)
  Returns newly created Side-Step Activity.
 
    [**CreateSideStepOnPlane**](#CreateSideStepOnPlane)
  Returns newly created Side-Step Activity.
 
    [**CreateWalkBwdOnArrArea**](#CreateWalkBwdOnArrArea)
  Returns newly created Walk Backward Activity on Arrangement Area.
 
    [**CreateWalkBwdOnPlane**](#CreateWalkBwdOnPlane)
  Returns newly created Walk Backward Activity.
 
    [**CreateWalkFwdOnArrArea**](#CreateWalkFwdOnArrArea)
  Returns newly created Walk Forward Activity.
 
    [**CreateWalkFwdOnPlane**](#CreateWalkFwdOnPlane)
  Returns newly created Walk Forward Activity

 ## Methods   

   **Parameters:**

     iPrevAct
       previous activity

   **Returns:** 
    oCreatedAutoWalk    newly created AutoWalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iArrArea
       Arrangment Area - Plane of Walk
 
     iNumPoints
       Number of Coplanar-Points defining the Walk Path
 
     iSearchInt
   	(see 

 for list of possible values) 
     iClearance
   	The clearance value to be used for detecting collision between objects
 
     iPoints
       Point values   x1,y1,z1 , x2,y2,z2, .... in iArrArea coordinates
 
   **Returns:** 
    oCreatedWalk    newly created WalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iPlaneProd
       Handle to Product
 
     iPlaneDef
       Walk Plane definition - 9 doubles
    FirstAxis(i,j,k), SecondAxis(i,j,k), OriginOfPlane(x,y,z) in iPlaneProd Coordinates
 
     iNumPoints
    
     iSearchInt
   	(see 

 for list of possible values) 
     iClearance
   	The clearance value to be used for detecting collision between objects
    Number of Coplanar-Points defining the Walk Path in Plane
 
     iPoints
       Point values   x1,y1,z1 , x2,y2,z2, .... iPlaneDef coordinates
 
   **Returns:** 
    oCreatedWalk    newly created WalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       Previous Activity
 
     iArrArea
       Arrangment Area - Plane of Walk
 
     iNumPoints
       Number of Coplanar-Points defining the Walk Path
 
     iSearchInt
    (see 

 for list of possible values) 
     iClearance
     The clearance value to be used for detecting collision between objects
 
     iPoints
       Point values    x1,y1,z1 , x2,y2,z2, .... in iArrArea coordinates
 
   **Returns:** 
    oCreatedWalk    Newly created WalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iPlaneProd
       Handle to Walk plane product
 
     iPlaneDef
       Walk Plane definition - 9 doubles
    FirstAxis(i,j,k), SecondAxis(i,j,k), OriginOfPlane(x,y,z) in iPlaneProd Coordinates
 
     iNumPoints
       Number of Coplanar-Points defining the Walk Path in Plane
 
     iSearchInt
   	(see 

 for list of possible values) 
     iClearance
   	The clearance value to be used for detecting collision between objects
 
     iPoints
       Point values   x1,y1,z1 , x2,y2,z2, .... iPlaneDef coordinates
 
   **Returns:** 
    oCreatedWalk    newly created WalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity

   **Returns:** 
    oHAG    newly created HumanActivityGroup
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iCalledTask
       The Human Task that has to be called from the Call Task Activity

   **Returns:** 
    oCreatedHumanCallTaskAct    newly created Human Call Task activity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity

   **Returns:** 
    oCreatedMTP    newly created MoveToPostureActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iPickType
   	  Pick Type: SINGLE_HAND or BOTH_HANDS
 
     bCreateCstWithPickingHand
   	  Boolean flag to indicate whether constraint has to be created between the picked object and picking hand
 
     iPickingHand
       picking hand: HAND_RIGHT or HAND_LEFT
 
     iPickedProducts
       List of picked products

   **Returns:** 
    oCreatedPick    newly created PickActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iPlacedProducts
       List of products to be placed
 
     iPlaceOffset
       Offset to be maintainted between the placing hand and the object. 
	 The offset has to be specified as the relative trnsformation between the placing hand
	 and the object to be placed. The first 9 entries correspond to the rotation matrix and the  
	 next 3 entries correspond to the position vector. 

   **Returns:** 
    oCreatedPlace    Newly created PlaceActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iArrArea
       Arrangment Area - Plane of Walk
 
     iStartPt
       Start Point - x,y,z in iArrArea coordinates
 
     iEndPt
       End Point - x,y,z in iArrArea coordinates

   **Returns:** 
    oCreatedWalk    newly created WalkActivity


   **Parameters:**

     iPrevAct
       previous activity
 
     iPlaneProd
       Handle to Product
 
     iPlaneDef
       Walk Plane definition - 9 doubles
    FirstAxis(i,j,k), SecondAxis(i,j,k), OriginOfPlane(x,y,z) in oCGRProd Coordinates
 
     iStartPt
       Start Point - x,y,z in iPlaneDef coordinates
 
     iEndPt
       End Point - x,y,z in iPlaneDef coordinates

   **Returns:** 
    oCreatedWalk    newly created WalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iArrArea
       Arrangment Area - Plane of Walk
 
     iNumPoints
       Number of Coplanar-Points defining the Walk Path
 
     iPoints
       Point values   x1,y1,z1 , x2,y2,z2, .... in iArrArea coordinates

   **Returns:** 
    oCreatedWalk    newly created WalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iPlaneProd
       Handle to Product
 
     iPlaneDef
       Walk Plane definition - 9 doubles
    FirstAxis(i,j,k), SecondAxis(i,j,k), OriginOfPlane(x,y,z) in iPlaneProd Coordinates
 
     iNumPoints
       Number of Coplanar-Points defining the Walk Path in Plane
 
     iPoints
       Point values   x1,y1,z1 , x2,y2,z2, .... iPlaneDef coordinates

   **Returns:** 
    oCreatedWalk    newly created WalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iArrArea
       Arrangment Area - Plane of Walk
 
     iNumPoints
       Number of Coplanar-Points defining the Walk Path
 
     iPoints
       Point values    x1,y1,z1 , x2,y2,z2, .... in iArrArea coordinates

   **Returns:** 
    oCreatedWalk    newly created WalkActivity
 
   Example:  


   **Parameters:**

     iPrevAct
       previous activity
 
     iPlaneProd
       Handle to Walk plane product
 
     iPlaneDef
       Walk Plane definition - 9 doubles
    FirstAxis(i,j,k), SecondAxis(i,j,k), OriginOfPlane(x,y,z) in iPlaneProd Coordinates
 
     iNumPoints
       Number of Coplanar-Points defining the Walk Path in Plane
 
     iPoints
       Point values   x1,y1,z1 , x2,y2,z2, .... iPlaneDef coordinates

   **Returns:** 
    oCreatedWalk    newly created WalkActivity
 
   Example:  


---
