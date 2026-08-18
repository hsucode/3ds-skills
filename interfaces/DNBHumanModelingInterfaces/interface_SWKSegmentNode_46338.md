# SWKSegmentNode (Object)

***  This interface characterizes a segment node.***  

  A segment node is a convenient way to regroup segments.
  The segment nodes are the entities that appear under the
  manikin in the specification tree, and that regroup segments
  together (i.e. "Trunk", "Cervical", "Right Fingers").
---

 ## Property Index
 
    [**NbChildrenNodes**](#NbChildrenNodes)
  Returns the number of children segment nodes under this node.
 
    [**NbChildrenSegments**](#NbChildrenSegments)
  Returns the number of children segments under this node.

 ## Method Index
 
    [**GetSegment**](#GetSegment)
  Returns a specific child of the segment node, based on an index.
 
    [**GetSegmentNode**](#GetSegmentNode)
  Returns a specific child of the segment node, based on an index.
 
    [**MirrorCopyPosture**](#MirrorCopyPosture)
  Copy the posture on the equivalent segment node, on the other side
 of the manikin.
 
    [**ResetPosture**](#ResetPosture)
  Set the posture of all segment under this node back to their default position.
 
    [**SwapPosture**](#SwapPosture)
  Swap the posture with the equivalent segment node, on the other side
 of the manikin.

 ## Properties   

 ## Methods   

   **Parameters:**

     piIndex
     The index of the segment to retrieve.  
 The first segment is at index 0.  

 The value of this parameter should not be higher than the
 number of segments on this segment node, minus 1.

   **Parameters:**

     piIndex
     The index of the segment node to retrieve.  
 The first segment is at index 0.  

 The value of this parameter should not be higher than the
 number of children nodes on this segment node, minus 1.
