# ManufacturingToolMotion (Object)

*** A ManufacturingToolMotion for a Manufacturing Document.***  

---

 ## Method Index
 
    [**GetAttribute**](#GetAttribute)
  Retrieve by is name the attribute of a Manufacturing ToolMotion.
 
    [**GetFeedrate**](#GetFeedrate)
  Retrieves the Feedrate of a Manufacturing Point to point ToolMotion.
 
    [**GetGotoPtPointCoordinates**](#GetGotoPtPointCoordinates)
  Retrieves coordinates on the ToolMotion.
 
    [**GetPPWord**](#GetPPWord)
  Retrieves the content of a Manufacturing PP Word ToolMotion.
 
    [**GetType**](#GetType)
  Retrieves the type of a Manufacturing ToolMotion.
 
    [**SetFeedrate**](#SetFeedrate)
  Defines the feedrate of a Manufacturing Point to point ToolMotion.
 
    [**SetGotoPtPointCoordinates**](#SetGotoPtPointCoordinates)
  Defines coordinates on the ToolMotion.
 
    [**SetPPWord**](#SetPPWord)
  Adds a line containing iMessage to a Manufacturing PP Word ToolMotion.

 ## Methods   

 **Example:**
 The following example retreives in Diameter the attribute 
 MfgDiameter of the Manufacturing ToolMotion firstToolmotion


   **Parameters:**

     oFeedrateType
      **Legal values**: oFeedrateType can be:
   
     "RAPID"
     "LOCAL"
     "NONE"

     oFeedrate
      Feedrate value. (expressed in MKS units : m/s if linear feedrate, or m/turn if angular feedrate)  

   Feedrate value has a meaning only if oFeedrateType is "LOCAL"
 
 **Example:**
 The following example gets the feedrate type of a
 Manufacturing Point To Point Toolmotion submotion1


 **Example:**
 The following example gets coordinates on a
 Manufacturing Point To Point Toolmotion submotion1


 **Example:**
 The following example retrieves in Message the content
 of the Manufacturing PPWord Toolmotion firstToolmotion


   **Parameters:**

     oType
      **Legal values**: oType can be:
   
     "MfgSeqMotionPoint"
     "MfgSeqMotionPosition"
     "MfgSeqMotionDelta"

 **Example:**
 The following example retrieves in ThisType the type
 of the Manufacturing Toolmotion firstToolMotion


   **Parameters:**

     iFeedrateType
      **Legal values**: iFeedrateType can be:
   
     "RAPID"
     "LOCAL"
     "NONE"

     oFeedrate
      Feedrate value. (expressed in MKS units : m/s if linear feedrate, or m/turn if angular feedrate)  

   Feedrate value is taken into account only if iFeedrateType is "LOCAL"
 
 **Example:**
 The following example sets a local feedrate on a
 Manufacturing Point To Point Toolmotion submotion1


 **Example:**
 The following example sets coordinates on a
 Manufacturing Point To Point Toolmotion submotion1


 **Example:**
 The following example adds the line Message to the content
 of the Manufacturing PPWord Toolmotion firstToolmotion


---
