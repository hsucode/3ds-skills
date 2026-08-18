# HybridShapeHelix (Object)

*** Represents the hybrid shape helix feature object.***  

 **Role**: Allows to access data of the Helix feature.  
 This data includes:
 
 - axis
 - a starting point
 - a pitch
 - a height
 - 2 angle values

   **See also:** 

---

 ## Property Index
 
    [**Axis**](#Axis)
  Reads / Changes the Helix axis.
 
    [**ClockwiseRevolution**](#ClockwiseRevolution)
  Reads / Modifies the sense of revolutions .
 
    [**Height**](#Height)
  Reads the height of the Helix.
 
    [**InvertAxis**](#InvertAxis)
  Reads / Modifies the orientation .
 
    [**Pitch**](#Pitch)
  Reads the pitch of the Helix.
 
    [**Pitch2**](#Pitch2)
  Reads the Helix pitch2.
 
    [**PitchLawType**](#PitchLawType)
  Reads / Changes the Helix pitch law type.
 
    [**Profile**](#Profile)
  Reads / Changes the Helix profile.
 
    [**RevolNumber**](#RevolNumber)
  Reads the revolution number of the Helix.
 
    [**StartingAngle**](#StartingAngle)
  Reads the helix starting angle.
 
    [**StartingPoint**](#StartingPoint)
  Reads / Changes the starting point of the Helix.
 
    [**TaperAngle**](#TaperAngle)
  Reads the helix taper angle.
 
    [**TaperOutward**](#TaperOutward)
  Reads / Modifies the taper angle sense of variation.

 ## Method Index
 
    [**SetHeight**](#SetHeight)
  Sets the helix height.
 
    [**SetPitch**](#SetPitch)
  Sets the helix pitch.
 
    [**SetPitch2**](#SetPitch2)
  Changes the Helix pitch2 .
 
    [**SetRevolutionNumber**](#SetRevolutionNumber)
  Changes the Revolution Numbers.
 
    [**SetStartingAngle**](#SetStartingAngle)
  Sets the helix starting angle.
 
    [**SetTaperAngle**](#SetTaperAngle)
  Sets the helix taper angle.

 ## Properties   

   **Parameters:**

     Axis
         Helix axis.
   
Sub-element(s) supported (see 

 object):  CATIARectlinearTriDimFeatEdge or 
.

   **Parameters:**

     Clockwise
         FALSE   means that revolutions are counter-clockwise. 
      TRUE    means that revolutions are clockwise.

   **Parameters:**

     oHeight
         Height.

   **Parameters:**

     Invert
         FALSE   means that there is no invertion (natural orientation). 
      TRUE    to invert this orientation.

   **Parameters:**

     oPitch
         Pitch.

   **Parameters:**

     Pitch2
         Pitch2 for Helix.

   **Parameters:**

     LawType
         LawType for Helix.

   **Parameters:**

     Profile
         Profile for Helix.

   **Parameters:**

     oNbRevol
         Revolutions.

   **Parameters:**

     oStartingAngle
         Starting angle.

   **Parameters:**

     StartingPoint
         Starting point.
   
Sub-element(s) supported (see 

 object):  
.

   **Parameters:**

     oTaperAngle
         Taper angle.

   **Parameters:**

     TaperOutward
         FALSE   means that helix radius decreases. 
      TRUE    means that helix radius increases.

 ## Methods   

   **Parameters:**

     iHeight
         Height.

   **Parameters:**

     iPitch
         Pitch.

   **Parameters:**

     Pitch2
         Pitch2 for Helix.

   **Parameters:**

     NbRevol
         Number of revolutions for Helix.

   **Parameters:**

     oTaperAngle
         Starting angle.

   **Parameters:**

     iTaperAngle
         Taper angle.

---
