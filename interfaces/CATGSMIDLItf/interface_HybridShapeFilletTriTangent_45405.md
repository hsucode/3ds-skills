# HybridShapeFilletTriTangent (Object)

*** Fillet Tri-Tangent feature.***  

 **Role**: Manipulation of Fillet Tri-Tangent feature
 Allows to access data of the Fillet Tri-Tangent feature created by using three
 support surfaces, their orientation, and options
 (supports trimming and fillet extremities type)
 
   **See also:** 

---

 ## Property Index
 
    [**FirstElem**](#FirstElem)
  Returns or sets the first support surface feature.
 
    [**FirstOrientation**](#FirstOrientation)
  Returns or sets  the first orientation used to specify fillet center position.
 
    [**RemoveElem**](#RemoveElem)
  Returns or sets  the support surface to remove feature.
 
    [**RemoveOrientation**](#RemoveOrientation)
  Returns or sets  the third orientation used to specify fillet center position.
 
    [**RibbonRelimitationMode**](#RibbonRelimitationMode)
  Returns or sets  fillet ribbon relimitation mode (or fillet extremities mode).
 
    [**SecondElem**](#SecondElem)
  Returns or sets  the Second support surface feature.
 
    [**SecondOrientation**](#SecondOrientation)
  Returns or sets  the Second orientation used to specify fillet center position.
 
    [**SupportsTrimMode**](#SupportsTrimMode)
  Returns or sets whether support surfaces are trimmed or not.

 ## Method Index
 
    [**InvertFirstOrientation**](#InvertFirstOrientation)
  Inverts first orientation used to specify fillet center position.
 
    [**InvertRemoveOrientation**](#InvertRemoveOrientation)
  Inverts third orientation used to specify fillet center position.
 
    [**InvertSecondOrientation**](#InvertSecondOrientation)
  Inverts second orientation used to specify fillet center position.

 ## Properties   

 **Example**:
 
 This example retrieves in `FirstElem` the first support element 
 used by the `HybShpFilletTriTangent` hybrid shape feature.


 **Example**:
 
 This example retrieves in `SecondElem` the Second support element 
 used by the `HybShpFilletTriTangent` hybrid shape feature.


   **Parameters:**

     oElem
       Second support surface feature.

 ## Methods   
