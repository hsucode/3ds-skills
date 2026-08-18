# SfmOpening (Object)

*** Defines Edition Techniques for Openings created using sketch and 3D Object.***  

---

 ## Property Index
 
    [**CreationMode**](#CreationMode)
  Returns or Sets the Opening Creation Mode.
 
    [**Direction**](#Direction)
  Returns or Sets the Direction for a Wire Element Case.
 
    [**IntersectingElement**](#IntersectingElement)
  Returns or Sets the Intersecting Element to Create a Opening.
 
    [**MoldedSurface**](#MoldedSurface)
  Returns or Sets the Molded Surface for the Opening.

 ## Method Index
 
    [**GetDirection**](#GetDirection)
   Gets the Direction for Opening in the form of Vector.
 
    [**IsAPlateOpening**](#IsAPlateOpening)
   Determines if it is a Plate Opening or a Profile one.
 
    [**SetMasterMode**](#SetMasterMode)
   Sets Master mode on Copy Pasted Opening.

 ## Properties   

 ## Methods   

   **Parameters:**

     oDirection
    [out]     Direction vector

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example Gets the Direction for the Opening.


   **Parameters:**

     oStatus
    [out]     oStatus=0, if the Opening is on Plate
     oStatus=1, if the Opening is Not on Plate

   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example Checks weather the opening is a Plate Opening.


   **Returns:** 
    `S_OK` if everything ran ok
 
 Example:
 
 This Example Sets Master Mdoe on a Copy Pasted Opening.


---
