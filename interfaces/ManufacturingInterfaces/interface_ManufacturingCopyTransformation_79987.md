# ManufacturingCopyTransformation (Object)

*** Interface representing the Manufacturing Copy Transformation object.***  

 **Role**: Component that implements CATIAManufacturingCopyOrder is MfgCopyOrder. 
 This interface allows to modify the Copy Tranformation and to get the start and end points
 of the computed trajectory.---

 ## Method Index
 
    [**AddOperation**](#AddOperation)
  Add a Manufacturing Operation to a Copy Transformation.
 
    [**GetTrajectoryEndPointCoord**](#GetTrajectoryEndPointCoord)
  Retrieves the Manufacturing Copy Order trajectory end point.
 
    [**GetTrajectoryStartPointCoord**](#GetTrajectoryStartPointCoord)
  Retrieves the Manufacturing Copy Order Operation's trajectory start point.
 
    [**SetCopyTransformation**](#SetCopyTransformation)
  Set the 'Number of Copies', 'Ordering' and 'Transformation Type' of a Copy Tranformation.
 
    [**SetCopyTransformationTranslationAttributes**](#SetCopyTransformationTranslationAttributes)
  Set the 'Translation Type', 'Distance Along X', 'Distance Along Y' and 'Distance Along Z' of a 
 Copy Tranformation which has a Translation as transformation.

 ## Methods   

 **Example:**
 The following example adds a manufacturing operation myOperation, as a reference for the 
 Copy Transformation CopyTransformation


 **Example:**
 The following example retrieves in oEndPoint the end point
 of the Manufacturing Copy Order CopyOrder


 **Example:**
 The following example retrieves in oStartPoint the start point
 of the Machining Operation Operation


   **Parameters:**

     iOrdering
      **Legal values**: iOrdering can be
   
     "EachOperationNTime"	
     "AllOperationsNTime"	

     iTransformationType
      **Legal values**: iTransformationType can be
   
     "Translation"	
     "Rotation"		
     "Mirror"		
     "AxisToAxis"	
     "Scale"		
     "Affinity"		
     "Matrix"		
   
 **Example:**
 The following example does that for the Copy Transformation CopyTransformation :


   **Parameters:**

     iTranslationType
      **Legal values**: iTranslationType can be
   
     "AbsoluteCoordinates"	
     "CurrentCoordinates"	

     iDistanceAlongX
     distance along X in mm.
 
     iDistanceAlongY
     distance along Y in mm.
 
     iDistanceAlongZ
     distance along Z in mm.
 **Example:**
 The following example does that for the Copy Transformation CopyTransformation :


---
