# HybridShapeLineBisecting (Object)

*** Represents the hybrid shape bisecting line feature object.***  

 **Role**: To access the data of the hybrid shape bisecting line feature object.
 This data includes:
 
 - The two lines used to create the bisecting line
 - The reference point
 - The support
 - The start and end offsets
 - The orientation
 - The solution type
 
 Use the  CATIAHybridShapeFactory to create a HybridShapeAffinity object.
 
   **See also:** 

---

 ## Property Index
 
    [**BeginOffset**](#BeginOffset)
  Returns the start offset of the line.
 
    [**Elem1**](#Elem1)
  Returns or sets the first line used to create the bisecting line.
 
    [**Elem2**](#Elem2)
  Returns or sets the second line used to create the bisecting line.
 
    [**EndOffset**](#EndOffset)
  Returns the end offset of the line.
 
    [**Orientation**](#Orientation)
  Returns or sets the orientation used to compute the bisecting line.
 
    [**RefPoint**](#RefPoint)
  Returns or sets the reference point used to create the bisecting line.
 
    [**SolutionType**](#SolutionType)
  Returns or sets the solution type.
 
    [**Support**](#Support)
  Returns or sets the support used to create the bisecting line.

 ## Method Index
 
    [**GetLengthType**](#GetLengthType)
  Gets the length type
 Default is 0.
 
    [**GetSymmetricalExtension**](#GetSymmetricalExtension)
  Gets whether the symmetrical extension of the line is active.
 
    [**SetLengthType**](#SetLengthType)
  Sets the length type
 Default is 0.
 
    [**SetSymmetricalExtension**](#SetSymmetricalExtension)
  Sets the symmetrical extension of the line (start = -end).

 ## Properties   

   **Parameters:**

     oElem
       retrieve the support of the bisecting line.
   
Sub-element(s) supported (see 

 object):  see 
.

 ## Methods   

   **Parameters:**

     oType
      The length type = 0 : length               - the line is limited by its extremities
                   = 1 : infinite             - the line is infinite
                   = 2 : infinite start point - the line is infinite on the side of the start point
                   = 3 : infinite end point   - the line is infinite on the side of the end point

   **Parameters:**

     oSym
          Symetry flag

   **Parameters:**

     iType
      The length type = 0 : length               - the line is limited by its extremities
                   = 1 : infinite             - the line is infinite
                   = 2 : infinite start point - the line is infinite on the side of the start point
                   = 3 : infinite end point   - the line is infinite on the side of the end point

   **Parameters:**

     iSym
          Symetry flag

---
