# ProjectedToleranceZone (Object)

*** Interface for accessing projected tolerance zone informations of a TPS.***  

         ========|   Position      Length     
         /       |||
  Toleranced     |             |             |
  Surface  - - - +------->     +=============+
      \          |\       \               \
        \        | Origin Direction       Projected Tolerance Zone
         ========|---

 ## Property Index
 
    [**Length**](#Length)
  Retrieves length of the projected tolerance zone (in millimeters).
 
    [**Position**](#Position)
  Retrieves position of the projected tolerance zone (in millimeters).

 ## Method Index
 
    [**GetProjectedTolZoneReference**](#GetProjectedTolZoneReference)
  Retrieves reference axis of the projected tolerance zone.

 ## Properties   

 ## Methods   

   **Parameters:**

     opReference
        The first 3 values of opReference correspond to the X,Y and Z
     values of the origin point respectively and the next 3 values
     correspond to the X,Y and Z values of the direction respectively.

   Example:  


---
