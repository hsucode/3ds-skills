# SWKVision (Object)

***  This interface manages the vision of the manikin.***  

 It provides  

  access to the vision data (lines of sight, focal point...)
---

 ## Property Index
 
    [**ActiveLineOfSight**](#ActiveLineOfSight)
  Returns the active line of sight, according to the vision type.
 
    [**ActiveSide**](#ActiveSide)
  Returns the vision active side.
 
    [**AmbinocularAngle**](#AmbinocularAngle)
  Returns or sets the vision Ambinocular angle.
 
    [**BinocularAngle**](#BinocularAngle)
  Returns or sets the vision Binocular angle.
 
    [**CentralConeAngle**](#CentralConeAngle)
  Returns or sets the vision Central cone angle.
 
    [**FocalDistance**](#FocalDistance)
  Returns or sets the focal distance, in centimeters.
 
    [**FocalPointX**](#FocalPointX)
  Returns the x coordinate (in millimeters) of the focal point.
 
    [**FocalPointY**](#FocalPointY)
  Returns the y coordinate (in millimeters) of the focal point.
 
    [**FocalPointZ**](#FocalPointZ)
  Returns the z coordinate (in millimeters) of the focal point.
 
    [**MonocularAngle**](#MonocularAngle)
  Returns or sets the vision Monocular angle.
 
    [**PonctumProximum**](#PonctumProximum)
  Returns or sets the ponctum proximum, in centimeters.
 
    [**PonctumRemotum**](#PonctumRemotum)
  Returns or sets the ponctum remotum, in centimeters.
 
    [**Type**](#Type)
  Returns or sets the vision type.
 
    [**VerticalBottomAngle**](#VerticalBottomAngle)
  Returns or sets the vision Vertical Bottom angle.
 
    [**VerticalTopAngle**](#VerticalTopAngle)
  Returns or sets the vision Vertical Top angle.

 ## Method Index
 
    [**CloseVisionWindows**](#CloseVisionWindows)
  Closes all open vision windows relating to the manikin on which the
 ## Properties   

 **N.B.**: if the value is `-1.0`,  

 then the focal distance is set to infinite.

 ## Methods   

   **Parameters:**

     piFocalDistance
    The focal distance (measured from the active eye), which is a horizontal straight distance, measured in centimeters.

     piVAngle
    The vertical angle (in radians) between the focal point and  
 the active eye (positive angle deviates up, negative angle deviates down).

     piHAngle
    The horizontal angle (in radians) between the focal  
 point and the active eye (positive angle deviates left, negative angle deviates right).

 **N.B.**: the manikin's eyes will move only if it is able  

 to reach the specified point.

 **N.B.**: the manikin's eyes will move only if it is able  

 to reach the specified point.
