# StrMember (Object)

*** Represents a member object.***  

 The member object aggregates a section coming
 from a catalog, a support and two extremities.

 The member object inherits all methods from the structure object and the 
 product object.---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns or set the orientation of the section on the support object.
 
    [**AngleParameter**](#AngleParameter)
  Returns the parameter used to define the orientation of the section on the
 support object.
 
    [**CurrentAnchorPointName**](#CurrentAnchorPointName)
  Returns or sets the current anchor point used to locate the section on the
 support object.
 
    [**EndExtremity**](#EndExtremity)
  Returns the member's end extremity object.
 
    [**InputSupport**](#InputSupport)
  Retrieves the input support.
 
    [**Section**](#Section)
  Returns or sets the section object.
 
    [**StartExtremity**](#StartExtremity)
  Returns the member's start extremity object.
 
    [**Support**](#Support)
  Retrieves the result support object.
 
    [**SurfaceReference**](#SurfaceReference)
  Retrieves or sets the surface reference object for the member.

 ## Method Index
 
    [**CreateCutback**](#CreateCutback)
  Creates a cutback object between two member objects.
 
    [**Flip**](#Flip)
  Flips the section.
 
    [**Rotate**](#Rotate)
   Rotates the section on its support object.

 ## Properties   

 **Example:**
 
 This example sets the reference object to null.


 ## Methods   

   **Parameters:**

     iMember
   	The relimiting member
 
     iCutback
   	The type of the cutback.
 
     iOffset
   	The offset used in the cutback.

   Example:  
