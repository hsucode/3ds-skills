# Sweep (Object)

*** Represents the sweep shape.***  

 It is the base object for ribs and slots.---

 ## Property Index
 
    [**AnchorDirReverse**](#AnchorDirReverse)
  Returns the Sweep AnchorDirReverse flag (for Sweep Move Profile only).
 
    [**CenterCurve**](#CenterCurve)
  Returns the sketch used as the sweep center curve.
 
    [**CenterCurveElement**](#CenterCurveElement)
  Returns or sets the center curve .
 
    [**IsThin**](#IsThin)
  Returns the Sweep thin flag.
 
    [**MergeEnd**](#MergeEnd)
  Returns the Sweep merge end flag (for thin Sweep only).
 
    [**MergeMode**](#MergeMode)
  Returns or sets the end mode .
 
    [**MoveProfileToPath**](#MoveProfileToPath)
  Returns the Sweep MoveProfileToPath flag (for Sweep Move Profile only).
 
    [**NeutralFiber**](#NeutralFiber)
  Returns the Sweep neutral fiber flag (for thin Sweep only).
 
    [**NormalAxisDirReverse**](#NormalAxisDirReverse)
  Returns the Sweep NormalAxisDirReverse flag (for Sweep Move Profile only).
 
    [**PullingDirElement**](#PullingDirElement)
  Returns or sets the pulling direction .
 
    [**ReferenceSurfaceElement**](#ReferenceSurfaceElement)
  Returns or sets the reference surface .

 ## Method Index
 
    [**SetKeepAngleOption**](#SetKeepAngleOption)
   Actives KeepAngleOption.

 ## Properties   

   **Returns:** 
    oAnchorDirReverse   The oAnchorDirReverse flag as a boolean 
 
 **Example:**

 **Example:**
 The following example returns in centerCurve 
 the sketch used as center curve by the
 firstSweep sweep object:


   **Returns:** 
    oIsThin   The thin flag as a boolean 
 
 **Example:**
 The following example saves in thinFlag the thin flag of
 Sweep firstSweep, and then sets it so that it will be now thin :


   **Returns:** 
    oIsMergeEnd   The merge end flag as a boolean 
 
 **Example:**
 The following example saves in MergeEndFlag the merge end flag of
 Sweep firstSweep, and then sets it so that merge end will be required :


   **Returns:** 
    oIsMoveProfileToPath   The MoveProfileToPath flag as a boolean 
 
 **Example:**

   **Returns:** 
    oIsNeutralFiber   The neutral fiber flag as a boolean 
 
 **Example:**
 The following example saves in NeutralFiberFlag the neutral fiber flag of
 Sweep firstSweep, and then sets it so that it will be now neutral fiber :


   **Returns:** 
    oNormalAxisDirReverse   The oNormalAxisDirReverse flag as a boolean 
 
 **Example:**

 ## Methods   
