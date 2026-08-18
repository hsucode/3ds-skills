# SWKSegment (Object)

***  This interface deals with a segment of a manikin.***  

---

 ## Property Index
 
    [**AttachSize**](#AttachSize)
  Returns the number of objects currently attached to the segment.
 
    [**EndPositionX**](#EndPositionX)
  Returns the global x coordinate of the endpoint of the segment.
 
    [**EndPositionY**](#EndPositionY)
  Returns the global y coordinate of the endpoint of the segment.
 
    [**EndPositionZ**](#EndPositionZ)
  Returns the global z coordinate of the endpoint of the segment.
 
    [**IsDOFAt0**](#IsDOFAt0)
  Returns `**True**` if there is a DOF
 at index 0, `**False**` otherwise.
 
    [**IsDOFAt1**](#IsDOFAt1)
  Returns `**True**` if there is a DOF
 at index 1, `**False**` otherwise.
 
    [**IsDOFAt2**](#IsDOFAt2)
  Returns `**True**` if there is a DOF
 at index 2, `**False**` otherwise.
 
    [**IsOnHand**](#IsOnHand)
  This property is **True** if this segment belongs to
 the manikin's hand.
 
    [**IsOnLeftSide**](#IsOnLeftSide)
  This property is **True** if this segment is on the
 left side of the manikin.
 
    [**IsOnRightSide**](#IsOnRightSide)
  This property is **True** if this segment is on the
 right side of the manikin.
 
    [**IsOnSpine**](#IsOnSpine)
  This property is **True** if this segment belongs to
 the manikin's spine.
 
    [**Length**](#Length)
  Returns the length of the segment, in centimeters.
 
    [**MirrorSegment**](#MirrorSegment)
  This property returns the equivalent segment, but on the
 opposite side (ex.
 
    [**NbDOFs**](#NbDOFs)
  Returns the number of degrees of freedom on the current segment.

 ## Method Index
 
    [**ApplyPosition**](#ApplyPosition)
    Applies a new relative position for the segment.
 
    [**Attach**](#Attach)
  Attach a geometry to the segment.
 
    [**CreateReachEnvelope**](#CreateReachEnvelope)
  This method creates and displayed the reach envelope on the
 current segment.
 
    [**DestroyReachEnvelope**](#DestroyReachEnvelope)
  This method destroys the reach envelope previously created
 for this segment.
 
    [**Detach**](#Detach)
  Detach a geometry previously attached to the segment.
 
    [**DetachAll**](#DetachAll)
  Detach all objects attached so far to the segment.
 
    [**GetAttachedObject**](#GetAttachedObject)
  Retrieve one object currently attached to the segment.
 
    [**GetDOF**](#GetDOF)
  Returns a specific degree of freedom of the segment.
 
    [**GetIKOffset**](#GetIKOffset)

    [**GetIKPosition**](#GetIKPosition)

    [**IsAttached**](#IsAttached)

    [**IsObjectReachable**](#IsObjectReachable)
  Reachability check.
 
    [**IsReachable**](#IsReachable)
  Reachability check.
 
    [**LockPosture**](#LockPosture)
  Lock the posture of the segment.
 
    [**MirrorCopyAngularLimitations**](#MirrorCopyAngularLimitations)
  Mirror copy the angular limitations of the segment.
 
    [**MirrorCopyPosture**](#MirrorCopyPosture)
  Copy the posture on the equivalent segment, on the other side
 of the manikin.
 
    [**MirrorCopyPrefAngles**](#MirrorCopyPrefAngles)
  Mirror copy the preferred angles of the segment.
 
    [**Optimize**](#Optimize)
  Sets the limits to match the best PrefAngle for the DOF piDOFId

    [**RemoveLimits**](#RemoveLimits)
  Removes the angular limitations of the segment.
 
    [**ResetAngularLimitations**](#ResetAngularLimitations)
  Reset the angular limitations of the segment depending on piReset:
 0 -> 2 OR 3 OR 4 depending of the first encountered.
 
    [**ResetPosture**](#ResetPosture)
  Set the segment's posture back to its default position.
 
    [**ResetPrefAngles**](#ResetPrefAngles)
  Reset the preferred angles of the segment.
 
    [**SetPercentage**](#SetPercentage)
  Sets the angular limitations to a percentage for the DOF piDOFId

    [**SetPosition**](#SetPosition)
    Sets a new absolute position for the segment.
 
    [**SwapAngularLimitations**](#SwapAngularLimitations)
  Swap the angular limitations of the segment.
 
    [**SwapPosture**](#SwapPosture)
  Swap the posture with the equivalent segment, on the other side
 of the manikin.
 
    [**SwapPrefAngles**](#SwapPrefAngles)
  Swap the preferred angles of the segment.

 ## Properties   

 ## Methods   

   **Parameters:**

     piPositionIncrement
      The new position to combine with the segment's current position.  

   This array must contain 12 numbers, and msut be initialized
   using the four columns of a transformation matrix.

   The first nine components represent the rotation matrix.  

   The last three components represent the translation vector.  

     piStartSegment
    The short name of the first segment of the kinematics chain. The short name specified has to identify a
 valid segment, which is an ancestor of the current one.
 For instance, is the segment to position is the right hand, then
 that start segment might be "RSArCl" (right clavicular).

 If the string "Default" is specified, then the start segment
 will be automatically chosen.

   Example:  


   **Parameters:**

     piObjectToAttach
    The object to attach. This object must be a movable object.

 Once the attach relationship is made, the object's postition
 will be updated every time the segment moves.

   **Parameters:**

     piObjectToDetach
    The object to detach. This object's will no longer be driven by the segment's
 position.

   **Parameters:**

     piIndex
    The index of the object to retrieve.  First attached object is at index 0.

   **Parameters:**

     piDOFNumber
     The index of the DOF to retrieve.  
 This parameter must be either 0, 1 or 2.

   **Returns:** 
    The IK offset for this segment.

   **Returns:** 
    The position used for IK on this segment.

   **Returns:** 
    `**true**` if the object passed in the parameter is attached to the segment,
 `**false**`
 otherwise.

   **Returns:** 
    `**true**` if the object passed is reachable by the segment,
 `**false**`
 otherwise.  The position taken is that of the center of the object.

   **Returns:** 
    `**true**` if the location expressed in the coordinates is reachable by the segment,
 `**false**`
 otherwise.

   **Parameters:**

     piNewPosition
      The new position to place the segment.  

   This array must contain 12 numbers, and msut be initialized
   using the four columns of a transformation matrix.

   The first nine components represent the rotation matrix.  

   The last three components represent the translation vector.  

     piStartSegment
    The short name of the first segment of the kinematics chain. The short name specified has to identify a
 valid segment, which is an ancestor of the current one.
 For instance, is the segment to position is the right hand, then
 that start segment might be "RSArCl" (right clavicular).

 If the string "Default" is specified, then the start segment
 will be automatically chosen.

   Example:  
