# SfmStiffenerOnFreeEdge (Object)

*** Interface to manage different attributes of Stiffener on free edge.***  

 **Role**: Provides access to Structural Functional Modeler's Stiffener on free edge.---

 ## Property Index
 
    [**FreeEdgeOffset**](#FreeEdgeOffset)
  Returns or sets the SFE's Free Edge offset.
 
    [**SectionAngle**](#SectionAngle)
  Returns or sets the SFE's section angle.
 
    [**SideOrientation**](#SideOrientation)
  Returns or sets the side orientation.

 ## Method Index
 
    [**GetFreeEdge**](#GetFreeEdge)
  Returns the Free Edge.
 
    [**GetMoldedSurface**](#GetMoldedSurface)
  Returns the molded surface.
 
    [**GetWelds**](#GetWelds)
  Gets Welds feature on operated SFE.
 
    [**SetFreeEdge**](#SetFreeEdge)
  Sets the Free Edge.

 ## Properties   

   **Parameters:**

     oOffset
    [out]      The retrieved Free Edge offset.
 
     iOffset
    [in]      The input Free Edge offset.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example retrieves in `Offset` the Free Edge offset of the `SfmStiffenerOnFreeEdge` feature.


   **Parameters:**

     oAngle
    [out]      The retrieved angle of the section of SFE.
 
     iAngle
    [in]      The retrieved angle of the section of SFE.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example retrieves in `Angle` the angle of the section of `SfmStiffenerOnFreeEdge` feature.


   **Parameters:**

     oOrientation
    [out]      The retrieved Side Orientation of SFE.
 
     iOrientation
    [in]      The input Side Orientation of SFE.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example retrieves side orientation of the Stiffener.


 ## Methods   

   **Parameters:**

     oFreeEdge
    [out]      The retrieved Free Edge.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example retrieves in `FreeEdge` the Free Edge of the `SfmStiffenerOnFreeEdge` feature.


   **Parameters:**

     oMoldedSurface
    [out]      The retrieved Molded Surface.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example retrieves `MoldedSurface` the molded surface of the `SfmStiffenerOnFreeEdge` feature.


   **Parameters:**

     iOperatingEle
    [in]     Operating element of the weld features.
 
     oWelds
    [out]      The retrieved Weld features.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example gets welds features of Split SFE.


   **Parameters:**

     iFreeEdge
    [in]      The input Free Edge.

   **Returns:** 
    `S_OK` if everything ran ok.

Example:

 This example sets `FreeEdge` the Free Edge of the `SfmStiffenerOnFreeEdge` feature.


---
