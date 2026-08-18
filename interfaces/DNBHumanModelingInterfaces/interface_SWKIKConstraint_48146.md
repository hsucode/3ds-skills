# SWKIKConstraint (Object)

***  This interface manages the constraint of the manikin.***  

 It provides 
  access to the constraints data (ID, EndEffector, StartSegment,...)
---

 ## Property Index
 
    [**Active**](#Active)
  Returns or sets the constraint activity.
 
    [**AngleCriteria**](#AngleCriteria)
  Returns or sets the angle criteria that will be used to
 evaluate success or failure of the constraint resolution.
 
    [**AngleToTarget**](#AngleToTarget)
  Returns the angle (in radians) from the constraint end effector
 to the target.
 
    [**DistanceCriteria**](#DistanceCriteria)
  Returns or sets the distance criteria that will be used to
 evaluate success or failure of the constraint resolution.
 
    [**DistanceToTarget**](#DistanceToTarget)
  Returns the distance (in mm) from the constraint end effector
 to the target.
 
    [**EndEffector**](#EndEffector)
  Returns or sets the end effector of the IK chain of the constraint.
 
    [**Identifier**](#Identifier)
  Returns the identifier(ID) of the constraint.
 
    [**IsSuccess**](#IsSuccess)
  Returns whether the resolution of this constraint is a success or a
 failure, given the current criteria.
 
    [**Manikin**](#Manikin)
  Returns the manikin which owns this IK constraint.
 
    [**Priority**](#Priority)
  Returns or sets the priority of the constraint.
 
    [**RotationOffsetAngle**](#RotationOffsetAngle)
  Returns or sets the rotation offset angle for the 3D plane constraint.
 
    [**StartSegment**](#StartSegment)
  Returns or sets the first segment of the body to be driven by this constraint.
 
    [**TransferWithTarget**](#TransferWithTarget)
  Returns or sets the Transfer With Target property.
 
    [**UserType**](#UserType)
  Returns the user type of the constraint.

 ## Method Index
 
    [**GetConstraintElement**](#GetConstraintElement)
  Returns a reference to the target object of the constraint (if any).
 
    [**GetEndEffector**](#GetEndEffector)
  Returns the end effector of the IK chain of the constraint.
 
    [**GetStartSegment**](#GetStartSegment)
  Returns the start segment of the IK chain of the constraint.
 
    [**GetTargetLine**](#GetTargetLine)
  Get the target points coordinates of a line
 This method retrieves the origin point coordinates as (x, y, z) data
 and the direction value of a line.
 
    [**GetTargetPlane**](#GetTargetPlane)
  Get the target points coordinates of a line
 This method retrieves the origin point coordinates as (x, y, z) data
 and the direction value of a line.
 
    [**GetTargetPoint**](#GetTargetPoint)
  Get the target point coordinates.
 
    [**ResetTarget**](#ResetTarget)
  Reset the offset of the target object
 (i.
 
    [**SetConstraintElement**](#SetConstraintElement)
  Set the target object to follow.
 
    [**SetTargetLine**](#SetTargetLine)
  Set the target line to follow.
 
    [**SetTargetPlane**](#SetTargetPlane)
  Set the target plane to follow.
 
    [**SetTargetPoint**](#SetTargetPoint)
  Set the target point to follow.

 ## Properties   

 ## Methods   

   **Parameters:**

     poTargetLineCoord
    The array of 6 data containing target point  coordinates as x, y, z respectively and the x, y, z direction values
 for the target line.

   **Parameters:**

     poTargetLineCoord
    The array of 9 data containing origin point  coordinates as x, y, z, the first normalized direction as x, y, z 
 coordinates and the x, y, z ortho-normalized direction values
 for the target plane.

   **Parameters:**

     poTargetPtCoord
    The array containing target point coordinates  as x, y, z respectively, the x coordinate being the first data in the
 array.

   **Parameters:**

     piConstraintElement
    A reference to the target object  
 This target object can be either a wireframe 

 object such as a plane or a line, or a boundary
 representation object such as a face, a vertex or an edge.
 In the case of a 'Fix on' constraint, the target object must
 be the product (
CATIAProduct) associated with the constraint.
 
     piConstraintType
    The type of the constraint.  
 This parameter can take the following values:
 "Coincidence", "Contact", "Contact2D", "Contact3D",
 "FixPositon", "FixOrientation", "FixPositonAndOrientation",
 "FixOnPositon", "FixOnOrientation" and "FixOnPositonAndOrientation".

   **Parameters:**

     piConstraintElement
    A reference to the target object  
 This target object must be the product (

CATIAProduct) associated with the constraint.

     piStartPointX
    The x coordinate of the start point of the line, relatively to the father object.

     piStartPointY
    The y coordinate of the start point of the line, relatively to the father object.

     piStartPointZ
    The z coordinate of the start point of the line, relatively to the father object.

     piEndPointX
    The x coordinate of the end point of the line, relatively to the father object.

     piEndPointY
    The y coordinate of the end point of the line, relatively to the father object.

     piEndPointZ
    The z coordinate of the end point of the line, relatively to the father object.

     piConstraintType
    The type of the constraint.  
 This parameter can take the values "Contact", "Contact2D",
 "Contact3D" or "Coincidence".

   **Parameters:**

     piConstraintElement
    A reference to the target object  
 This target object must be the product (

CATIAProduct) associated with the constraint.

     piOriginX
    The x coordinate of the origin of the plane, relatively to the father object.

     piOriginY
    The y coordinate of the origin of the plane, relatively to the father object.

     piOriginZ
    The z coordinate of the origin of the plane, relatively to the father object.

     piNormalX
    The x coordinate of the normal vector of the plane, relatively to the father object.

     piNormalY
    The y coordinate of the normal vector of the plane, relatively to the father object.

     piNormalZ
    The z coordinate of the normal vector of the plane, relatively to the father object.

     piConstraintType
    The type of the constraint.  
 This parameter can take the values "Contact", "Contact2D",
 "Contact3D" or "Coincidence".

   **Parameters:**

     piConstraintElement
    A reference to the target object  
 This target object must be the product (

CATIAProduct) associated with the constraint.

     piCoordX
    The x coordinate of the point, relatively to the father object.

     piCoordY
    The y coordinate of the point, relatively to the father object.

     piCoordZ
    The z coordinate of the point, relatively to the father object.

---
