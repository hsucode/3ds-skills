# SfmSuperPlate (Object)

*** Interface to manage the Structure Functional Modeler SuperPlate object.***  

 **Role**:  Allows accessing and setting of SuperPlate's data.
 
   **See also:** 

---

 ## Property Index
 
    [**LimitMode**](#LimitMode)
  Returns or sets the SuperPlate's limit mode.
 
    [**MoldedSurface**](#MoldedSurface)
  Returns the molded surface.
 
    [**SplitPlates**](#SplitPlates)
  Returns the SplitPlates.
 
    [**SplitPlatesObjects**](#SplitPlatesObjects)
  Returns the SplitPlates.
 
    [**Support**](#Support)
  Returns the SuperPlate's support.
 
    [**SupportOffset**](#SupportOffset)
  Returns or sets the SuperPlate's support offset.
 
    [**SupportOffsetParam**](#SupportOffsetParam)
  
    [**Thickness**](#Thickness)
  Returns or sets the SuperPlate's Thickness.

 ## Method Index
 
    [**AddLimit**](#AddLimit)
  Adds one object to the list of connected object.
 
    [**GetFreeEdges**](#GetFreeEdges)
  Returns the Free Edges of Super Plate.
 
    [**GetSlotsOnPlate**](#GetSlotsOnPlate)
  Retrieves Slots on Plate.
 
    [**GetSplitPlateAttributes**](#GetSplitPlateAttributes)
  Returns the SplitPlate(ChildPlate) Attributes(Thickness,Material,Grade).
 
    [**InvertLimit**](#InvertLimit)
  Invert a limit orientation by its index or its name.
 
    [**LimitOrientations**](#LimitOrientations)
  Returns the orientation of the limits.
 
    [**Limits**](#Limits)
  Returns the limits.
 
    [**RemoveLimit**](#RemoveLimit)
  Removes one object from the list of limits by its index or its name.
 
    [**Run**](#Run)
  Build the SplitPlates.
 
    [**SetAsLastLimit**](#SetAsLastLimit)
  Adds one limit at the end of the list.
 
    [**SetSplitPlateAttributes**](#SetSplitPlateAttributes)
  Set the SplitPlate(ChildPlate) Attributes(Thickness,Material,Grade).

 ## Properties   

 ## Methods   

   **Parameters:**

     iLimit
    [in]     New Limit to add.
 
     iOrientation
    [in]    iOrientation value can be selected from
 InvertOrientation           =   -1,
 UnknownOrientation          =    0,
 SameOrientation             =    1, 
 GlobalOrientation(Xp)       =    2,  
 GlobalOrientation(Xm)       =    3,  
 GlobalOrientation(Yp)       =    4,  
 GlobalOrientation(Ym)       =    5,  
 GlobalOrientation(Zp)       =    6, 
 GlobalOrientation(Zm)       =    7,  
 GlobalOrientation_Inside    =    8,  [SameOrientation ]
 GlobalOrientation_Outside   =    9,  [InvertOrientation ] 
 GlobalOrientation_LInboard  =    10  [Toward  center  line]
 GlobalOrientation_LOutboard =    11  [Opposite  of  previous  one ]
 GlobalOrientation_TInboard  =    12  [Toward  midship ]
 GlobalOrientation_TOutboard =    13  [Opposite  of  previous  one]

Example:

 This example adds one limit to Deck Plate, and keeps Fore Side.


   **Parameters:**

     oSfmSlots
    [out]      Slots.

   **Returns:** 
    `S_OK` if everything ran ok

Example:

 This example gets the Slots.


   **Parameters:**

     iSplitPlateNumber
    [in]     This Number is the Split Plate number desired.
 
     oThickness
    [out]     Thickness of the child Plate.
 
     oMaterialName
    [out]     Material of the child Plate.
 
     oGradeName
    [out]     Grade of the child Plate.

Example:

 This example retrieves the attributes of the ChildPlate.


   **Parameters:**

     iSplitPlateNumber
    [in]     iSplitPlateNumber will be 1,2,3...
 
     iThickness
    [in]     Thickness of the child Plate.
 
     iMaterialName
    [in]     Material of the child Plate.
 
     iGradeName
    [in]     Grade of the child Plate.

Example:

 This example sets the attributes of the ChildPlate.


---
