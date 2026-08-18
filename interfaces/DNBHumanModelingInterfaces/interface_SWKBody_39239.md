# SWKBody (Object)

***  This interface represents the body of the manikin.***  

  It provides access to the manikin structure.
---

 ## Property Index
 
    [**CenterOfGravity**](#CenterOfGravity)
  Returns the center of gravity of the current manikin.
 
    [**CenterOfGravityDisplayed**](#CenterOfGravityDisplayed)
  Returns or sets the display of the center of gravity.
 
    [**CentralConeDisplayed**](#CentralConeDisplayed)
  Returns or sets the central cone display of the active line of sight.
 
    [**ConeTypeBoundedCone**](#ConeTypeBoundedCone)
  Returns or sets the cone type display to bounded cone for the peripheral and central cone.
 
    [**ConeTypeBoundings**](#ConeTypeBoundings)
  Returns or sets the cone type display to boundings for the peripheral and central cone.
 
    [**ConeTypeFlat**](#ConeTypeFlat)
  Returns or sets the cone type display to flat for the peripheral and central cone.
 
    [**ConeTypeSpherical**](#ConeTypeSpherical)
  Returns or sets the cone type display to spherical for the peripheral and central cone.
 
    [**EllipsesDisplayed**](#EllipsesDisplayed)
  Returns or sets the display of the manikin ellipses.
 
    [**LineOfSightDisplayed**](#LineOfSightDisplayed)
  Returns or sets the display of the active line of sight.
 
    [**Memo**](#Memo)
  Returns or records miscellaneous user-added comments about the posture.
 
    [**NumberOfSegments**](#NumberOfSegments)
  Returns the number of segments of the body.
 
    [**PeripheralConeDisplayed**](#PeripheralConeDisplayed)
  Returns or sets the peripheral cone display of the active line of sight.
 
    [**Referential**](#Referential)
  Returns or sets the referential of the manikin.
 
    [**ReferentialDisplayed**](#ReferentialDisplayed)
  Returns or sets the display of the referential.
 
    [**SegmentsDisplayed**](#SegmentsDisplayed)
  Returns or sets the display of the segments.
 
    [**SkinDisplayed**](#SkinDisplayed)
  Returns or sets the display of the manikin surfaces (skin).
 
    [**SkinResolution**](#SkinResolution)
  Returns or sets the manikin skin resolution.

 ## Method Index
 
    [**ApplyPosition**](#ApplyPosition)
    Sets a new relative manikin position.
 
    [**GetSegment**](#GetSegment)
  Returns a specific segment of the body, based on an index.
 
    [**IsBalanced**](#IsBalanced)

    [**LockPosture**](#LockPosture)
  Lock the body in the given dof

    [**ResetAngularLimitations**](#ResetAngularLimitations)
  Resets the angular limitations depending on the param piReset:
 0 -> 2 OR 3 OR 4 depending of the first encountered.
 
    [**ResetAttaches**](#ResetAttaches)
  Reset the attaches of the body.
 
    [**ResetIKOffsets**](#ResetIKOffsets)
  Reset the offsets of the body.
 
    [**ResetPosture**](#ResetPosture)
  Set the manikin to the default (standing) posture.
 
    [**ResetPrefAngles**](#ResetPrefAngles)
  Reset the pref angles of the body.
 
    [**SetConeTypeBoundedCone**](#SetConeTypeBoundedCone)
  
    [**SetConeTypeBoundings**](#SetConeTypeBoundings)
  
    [**SetConeTypeFlat**](#SetConeTypeFlat)
  
    [**SetConeTypeSpherical**](#SetConeTypeSpherical)
  
    [**SetPosition**](#SetPosition)
    Sets a new absolute manikin position.
 
    [**SetPosture**](#SetPosture)
  Set the manikin to a specific predefined posture.
 
    [**SetToBestPosture**](#SetToBestPosture)
  Set the manikin to the posture that will provide it its maximum score.
 
    [**SwapAngularLimitations**](#SwapAngularLimitations)
  Swap the angular limitations of the body.
 
    [**SwapPosture**](#SwapPosture)
  Swap the posture with the equivalent segment, on the other side
 of the manikin.
 
    [**SwapPrefAngles**](#SwapPrefAngles)
  Swap the preferred angles of the body.

 ## Properties   

 ## Methods   

   **Parameters:**

     piPositionIncrement
      The new position to combine with the manikin's current position.  

   This array must contain 12 numbers, and msut be initialized
   using the four columns of a transformation matrix.

   The first nine components represent the rotation matrix.  

   The last three components represent the translation vector.  

   Example:  


   **Parameters:**

     piIndex
     The index of the segment to retrieve.  
 The first segment is at index 0.  

 The value of this parameter should not be higher than the
 number of segments on the body, minus 1.

   **Returns:** 
    True if the manikin is well-balaned, False otherwise.  
 Being well balanced means that the center of gravity of the manikin  

 falls inside its basis of support, given the manikin's current posture.

   **Parameters:**

     piNewPosition
      The new position to place the manikin.  

   This array must contain 12 numbers, and msut be initialized
   using the four columns of a transformation matrix.

   The first nine components represent the rotation matrix.  

   The last three components represent the translation vector.  

   Example:  


   **See also:** 
   
   **Parameters:**

     piKeepReferential
    keeps the referential after the change of the posture
