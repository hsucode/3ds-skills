# Prism (Object)

*** Prism-based features in Part Design : base for pad or pocket.***  

---

 ## Property Index
 
    [**DirectionOrientation**](#DirectionOrientation)
  Returns the prism direction orientation.
 
    [**DirectionType**](#DirectionType)
  Returns the prism direction type.
 
    [**FirstLimit**](#FirstLimit)
  Returns the first prism limit (one of the two).
 
    [**IsSymmetric**](#IsSymmetric)
  Returns the prism symmetry flag.
 
    [**IsThin**](#IsThin)
  Returns the prism thin flag.
 
    [**MergeEnd**](#MergeEnd)
  Returns the prism merge end flag (for thin prism only).
 
    [**NeutralFiber**](#NeutralFiber)
  Returns the prism neutral fiber flag (for thin prism only).
 
    [**SecondLimit**](#SecondLimit)
  Returns the second prism limit (one of the two).

 ## Method Index
 
    [**GetDirection**](#GetDirection)
  Returns the prism direction with absolute coordinates.
 
    [**ReverseInnerSide**](#ReverseInnerSide)
  Reverses the prism inner side when the profile is open.
 
    [**SetDirection**](#SetDirection)
  Sets the prism associative direction.

 ## Properties   

   **Returns:** 
    oOrientation   The direction orientation (see 
 for list of possible types) 
 **Example:**
 The following example saves in dirOrientation the direction orientation of
 prism firstPrism, and then sets it so that the direction will be now inversed :


   **Returns:** 
    oDirType   The direction type (see 
 for list of possible types) 
 **Example:**
 The following example saves in dirType the direction type of
 prism firstPrism, and then sets it so that the direction
 will be now normal to the sketch :


   **Returns:** 
    oFirstLimit   The first limit (see 
 for more information) 
 **Example:**
 The following example returns in firstLimit the first limit of
 prism firstPrism:


   **Returns:** 
    oIsSymmetric   The symmetry flag as a boolean 
 
 **Example:**
 The following example saves in symFlag the symmetry flag of
 prism firstPrism, and then sets it so that it will be now symmetric (from the base sketch) :


   **Returns:** 
    oIsThin   The thin flag as a boolean 
 
 **Example:**
 The following example saves in thinFlag the thin flag of
 prism firstPrism, and then sets it so that it will be now thin :


   **Returns:** 
    oIsMergeEnd   The merge end flag as a boolean 
 
 **Example:**
 The following example saves in MergeEndFlag the merge end flag of
 prism firstPrism, and then sets it so that merge end will be required :


   **Returns:** 
    oIsNeutralFiber   The neutral fiber flag as a boolean 
 
 **Example:**
 The following example saves in NeutralFiberFlag the neutral fiber flag of
 prism firstPrism, and then sets it so that it will be now neutral fiber :


   **Returns:** 
    oSecondLimit   The second limit (see 
 for more information) 
 **Example:**
 The following example returns in secondLimit the second limit of
 prism firstPrism:


 ## Methods   

   **Returns:** 
    ioDirection   The direction coordinates
 
 **Example:**
 The following example returns in dirArray the direction coordinates of
 prism firstPrism:


 **Example:**
 The following example reverses the current inner side of
 prism firstPrism :


   **Parameters:**

     iLine
     The support direction reference (see 

 for more information)   
 This reference can be valuated with a reference to a line or an edge.  

 The following 
 objects are supported:  
, 
 and 
. 
 **Example:**
 The following example sets the prism direction reference of
 prism firstPrism with prismDirRef line :


---
