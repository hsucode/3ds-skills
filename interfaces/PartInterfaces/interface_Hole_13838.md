# Hole (Object)

*** Hole Feature in Part Design.***  

---

 ## Property Index
 
    [**AnchorMode**](#AnchorMode)
  Returns the hole anchor mode.
 
    [**BottomAngle**](#BottomAngle)
  Returns the hole bottom angle.
 
    [**BottomLimit**](#BottomLimit)
  Returns the bottom limit.
 
    [**BottomType**](#BottomType)
  Returns the hole bottom type.
 
    [**CounterSunkMode**](#CounterSunkMode)
  Returns the mode of a countersunk hole .
 
    [**Diameter**](#Diameter)
  Returns the hole diameter.
 
    [**HeadAngle**](#HeadAngle)
  Returns the hole head angle.
 
    [**HeadDepth**](#HeadDepth)
  Returns the hole head depth.
 
    [**HeadDiameter**](#HeadDiameter)
  Returns the hole head diameter.
 
    [**HoleThreadDescription**](#HoleThreadDescription)
  Returns the hole thread description parameter.
 
    [**ThreadDepth**](#ThreadDepth)
  Returns the hole thread depth.
 
    [**ThreadDiameter**](#ThreadDiameter)
  Returns the hole thread diameter.
 
    [**ThreadPitch**](#ThreadPitch)
  Returns the hole thread pitch.
 
    [**ThreadSide**](#ThreadSide)
  Returns the hole thread side.
 
    [**ThreadingMode**](#ThreadingMode)
  Returns the hole threading mode.
 
    [**Type**](#Type)
  Returns the hole type.

 ## Method Index
 
    [**CreateStandardThreadDesignTable**](#CreateStandardThreadDesignTable)
  Creates a Standard Thread design table .
 
    [**CreateUserStandardDesignTable**](#CreateUserStandardDesignTable)
  Creates a UserStandard Thread design table .
 
    [**GetDirection**](#GetDirection)
  Returns the hole direction with absolute coordinates.
 
    [**GetOrigin**](#GetOrigin)
  Returns the origin point which the hole is anchored to.
 
    [**Reverse**](#Reverse)
  Reverses the hole direction .
 
    [**SetDirection**](#SetDirection)
  Sets the hole associative direction.
 
    [**SetOrigin**](#SetOrigin)
  Sets the origin point which the hole is anchored to.

 ## Properties   

   **Returns:** 
    oMode   The hole anchor mode (see 
 for list of possible types) 
 **Example:**
 The following example returns in holeAnchorMode the anchor mode of
 hole firstHole:


   **Returns:** 
    oBottomAngle    An Angle object controlling the hole bottom angle  (see 
 for more information) 
 **Example:**
 The following example returns in holeBottomAngle the bottom angle of
 hole firstHole:


   **Returns:** 
    oBottomLimit    A Limit object controlling the hole bottom limit (see 
 for more information) 
 **Example:**
 The following example returns in holeBottomLimit the bottom limit of
 hole firstHole:


   **Returns:** 
    oBottomType   The hole bottom type (see 
 for list of possible types) 
 **Example:**
 The following example returns in holeBottomType the bottom type of
 hole firstHole:


   **Returns:** 
    CSMode    Value of the countersunk mode (see 
 for list of possible types) 
 **Example:**
 The following example returns in CSMode the CSMode of
 hole firsthole:


   **Returns:** 
    oDiameter    A Length object controlling the hole diameter (see 
 for more information) 
 **Example:**
 The following example returns in holeDiam the diameter of
 hole firstHole:


   **Returns:** 
    oHeadAngle    An Angle object controlling the hole head angle (see 
 for more information) 
 **Example:**
 The following example returns in holeHeadAngle the head angle of
 hole firstHole:


   **Returns:** 
    oHeadDepth    A Length object controlling the hole head depth (see 
 for more information) 
 **Example:**
 The following example returns in holeHeadDepth the head depth of
 hole firstHole:


   **Returns:** 
    oHeadDiameter    A Length object controlling the hole head diameter (see 
 for more information) 
 **Example:**
 The following example returns in holeHeadDiam the head diameter of
 hole firstHole:


   **Returns:** 
    oThreadDescParam    A Parameter object controlling the hole thread description (see 
 for more information) 
 **Example:**
 The following example returns in holeThreadDescription the thread description (M12 etc) of
 hole firstHole:


   **Returns:** 
    oThreadDepth    A Length object controlling the hole thread depth (see 
 for more information) 
 **Example:**
 The following example returns in holeThreadDepth the thread depth of
 hole firstHole:


   **Returns:** 
    oThreadDiameter    A Length object controlling the hole thread diameter (see 
 for more information) 
 **Example:**
 The following example returns in holeThreadDiameter the thread diameter of
 hole firstHole:


   **Returns:** 
    oThreadPitch    A Length object controlling the hole thread pitch (see 
 for more information) 
 **Example:**
 The following example returns in holeThreadPitch the thread pitch of
 hole firstHole:


   **Returns:** 
    oThreadSide   The hole thread side (see 
 for list of possible sides) 
 **Example:**
 The following example returns in holeThreadSide the thread side of
 hole firstHole:


   **Returns:** 
    oThreadingMode   The hole threading mode (see 
 for list of possible types) 
 **Example:**
 The following example returns in holeThreadingMode the threading mode of
 hole firstHole:


   **Returns:** 
    oType   The hole type (see 
 for list of possible types) 
 **Example:**
 The following example returns in holeType the type of
 hole firstHole:


 ## Methods   

   **Parameters:**

     iStandardType
      Standard type for thread (see 

 for list of possible types) 
 **Example:**
 The following example creates a standard table for MetricThinPitch for
 hole firstHole:


   **Parameters:**

     iStandardName
      Name of the UserStandard thread. iStandardName should be empty if filepath is to be defined.
 
     iPath
      Path of the UserStandard file. iPath is empty if the filepath is already defined through CATReffilesPath.
 
 **Example1:**
 The following example creates a standard table for UserStandard for
 hole firstHole. The file path is already defined thru CATReffilesPath:

 
 **Example2:**
 The following example creates a standard table for UserStandard for
 hole firstHole when file path is not defined thru CATReffilesPath:


   **Returns:** 
    oDirection   The direction coordinates
 
 **Example:**
 The following example returns in dirArray the direction coordinates
 of hole firstHole:


   **Returns:** 
    oOrigin   A Safe Array made up of 3 doubles : X, Y, Z - Hole origin point coordinates
 
 **Example:**
 The following example returns in coordArray the coordinates of
 hole firstHole:


 **Example:**
 The following example reverses the current direction of
 hole firstHole:


   **Parameters:**

     iDirection
       A Reference object to an edge or a line (see 

 for more information)  
 The following 
 objects are supported:  
, 
 and 
. 
 **Example:**
 The following example sets the support direction of
 hole firstHole with holeDirRef direction reference :


   **Parameters:**

     iX
      Origin point x absolute coordinate
 
     iY
      Origin point y absolute coordinate
 
     iZ
      Origin point z absolute coordinate
 
 **Example:**
 The following example sets the coordinates of
 hole firstHole to 10., 20., -5. :


---
