# WalkActivity (Object)

*** ***  

---

 ## Property Index
 
    [**BodyPose**](#BodyPose)
  Returns or Sets Body Posture option
 (see 
 
    [**MotionBasis**](#MotionBasis)
  Returns or Sets Motion-Basis 
 (see 
 
    [**Stride**](#Stride)
  Returns or Sets Stride option
 (see 
 
    [**Swing**](#Swing)
  Returns or Sets Swing option
 (see 
 
    [**UserSpeed**](#UserSpeed)
  Returns or Sets Speed for Walk Activity
 
    [**UserTime**](#UserTime)
  Returns or Sets Time for Walk Activity
 
    [**WalkLength**](#WalkLength)
  Returns WalkLength for Walk Activity

 ## Method Index
 
    [**GetWalkCurveDefPoints**](#GetWalkCurveDefPoints)
  This gets the Walk Path definition Point

    [**HasPartRelation**](#HasPartRelation)
  Returns if there is any PartRelation

    [**SetWalkCurveDefPoints**](#SetWalkCurveDefPoints)
  This sets the Walk Path definition Point

    [**Update**](#Update)
  This method is the key-method to create children-MoveToPostures for a
 created Walk.

 ## Properties   

 ## Methods   

   **Parameters:**

     iNumPoints
       Number of Coplanar-Points defining the Walk Path in Plane
 
     adPoints
       Point values   x1,y1,z1 , x2,y2,z2, .... Area of Plane coordinates
    User needs to pass in sufficiently large-sized array

   **Returns:** 
    bFlag     TRUE, if there exist any Part-Relation

   **Parameters:**

     iNumPoints
       Number of Coplanar-Points defining the Walk Path in Plane
 
     adPoints
       Point values   x1,y1,z1 , x2,y2,z2, .... Area of Plane coordinates
