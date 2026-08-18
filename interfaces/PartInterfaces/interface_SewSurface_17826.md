# SewSurface (Object)

*** Represents the sewing  operation.***  

 It sews a shape using a sewing element,
 such as a surface or a face---

 ## Property Index
 
    [**Deviation**](#Deviation)
  Sets or Gets the maximum deviation allowed for smoothing operation in sewing command.
 
    [**DeviationMode**](#DeviationMode)
  Returns or sets the Deviation mode taken into account during Sew construction.
 
    [**SewingIntersectionMode**](#SewingIntersectionMode)
  Returns or sets the sewing mode .
 
    [**SewingSide**](#SewingSide)
  Returns or sets the sewing side .

 ## Method Index
 
    [**SetSurfaceSupport**](#SetSurfaceSupport)
  Sets the surface support for surfacic sew surface.
 
    [**SetVolumeSupport**](#SetVolumeSupport)
  Sets the volume support for volume sew surface.

 ## Properties   

 **Example**:
 This example retrieves in `DeviationValue` the maximum deviation value for the
 `Sew`feature.


 **Example**:
 
 This example retrieves in `oMode` the Deviation mode
 for the `Sew` feature.


 **Example:**
 The following example returns in sptSide the sewing side
 of the sew shape mySew, and then sets it to
 catPositiveSide:


 **Example:**
 The following example returns in sptSide the sewing side
 of the sew shape mySew, and then sets it to
 catPositiveSide:


 ## Methods   

   **Parameters:**

     iSupportSurface
       A Reference object to a surface (see 

 for more information)  

   **Parameters:**

     iVolume
       A Reference object to a volume (see 

 for more information)  
 
 **Example:**
 The following example sets the volume support of
 SewSurface firstSewSurface to volumeExtrude volume reference :


---
