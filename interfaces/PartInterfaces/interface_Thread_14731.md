# Thread (Object)

*** Represents the Thread feature.***  

 It threads or taps cylindrical surface .---

 ## Property Index
 
    [**Depth**](#Depth)
  Returns the thread/tap depth.
 
    [**Diameter**](#Diameter)
  Returns the thread/tap diameter.
 
    [**LateralFaceElement**](#LateralFaceElement)
  Returns or sets the lateral face (must be cylindrical) .
 
    [**LimitFaceElement**](#LimitFaceElement)
  Returns or sets the limit face (must be planar ) .
 
    [**Pitch**](#Pitch)
  Returns the thread/tap pitch.
 
    [**Side**](#Side)
  Returns the  thread or tap side.
 
    [**ThreadDescription**](#ThreadDescription)
  Returns the thread/tap description parameter.

 ## Method Index
 
    [**CreateStandardThreadDesignTable**](#CreateStandardThreadDesignTable)
  Creates a Standard Thread design table .
 
    [**CreateUserStandardDesignTable**](#CreateUserStandardDesignTable)
  Creates a UserStandard Thread design table .
 
    [**ReverseDirection**](#ReverseDirection)
  Swap the direction of the thread or the tap.
 
    [**SetExplicitPolarity**](#SetExplicitPolarity)
  Sets the thread polarity explicit.

 ## Properties   

   **Returns:** 
    oDepth    Value of the thread/tap depth 
 
 **Example:**
 The following example returns in Depth the depth of
 thread firstthread:


   **Returns:** 
    oDiameter    Value of the thread/tap diameter 
 
 **Example:**
 The following example returns in ThreadDiameter the diameter of
 thread firstthread:


   **Returns:** 
    oPitch    Value of the thread/tap pitch 
 
 **Example:**
 The following example returns in ThreadPitch the thread pitch of
 thread firstthread:


   **Returns:** 
    oThreadSide   The thread/tap side (see 
 for list of possible sides) 
 **Example:**
 The following example returns in ThreadSide the thread/tap side of
 thread firstthread:


   **Returns:** 
    oThreadDescParam    A Parameter object controlling the thread/tap description (see 
 for more information) 
 **Example:**
 The following example returns in threadDescription the thread description (M12 etc) of
 thread firstthread:


 ## Methods   

   **Parameters:**

     iStandardType
      Standard type for thread (see 

 for list of possible types) 
 **Example:**
 The following example creates a standard table for MetricThinPitch for
 thread firstthread:


   **Parameters:**

     iStandardName
      Name of the UserStandard thread. iStandardName should be empty if filepath is to be defined.
 
     iPath
      Path of the UserStandard file. iPath is empty if the filepath is already defined through CATReffilesPath.
 
 **Example1:**
 The following example creates a standard table for UserStandard for
 thread firstThread. The file path is already defined thru CATReffilesPath:

 
 **Example2:**
 The following example creates a standard table for UserStandard for
 thread firstThread when file path is not defined thru CATReffilesPath:


   **Parameters:**

     iThreadPolarity
      Standard type for thread (see 

 for list of possible types) 
 **Example:**
 The following example sets the thread polarity to Tap explicitly
 thread firstthread:


---
