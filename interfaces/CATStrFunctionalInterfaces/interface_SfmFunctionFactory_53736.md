# SfmFunctionFactory (Object)

*** Gets the Function Factory.***  

Example:

 This Example Retrieves SfmFunctionFactory from Part.

 ---

 ## Property Index
 
    [**SfmReferences**](#SfmReferences)
  Gets the list of Sfm References.

 ## Method Index
 
    [**CreateOpening**](#CreateOpening)
  Creates Opening on SuperPlate or a Profile using a sketch or 3DObject.
 
    [**CreateStandardOpening**](#CreateStandardOpening)
  Creates a StandardOpening on SuperPlate.
 
    [**GetOpeningMgr**](#GetOpeningMgr)
  Gets the Opening Manager.

 ## Properties   

 ## Methods   

   **Parameters:**

     iCategory
    [in]      Category of Opening
 
     iMode
    [in]       Enter 1: To Create Opening Using Sketch Mode
      Enter 0: To Create Opening Using 3D Object Mode
 
     iIntersectingElement
    [in]       Sketch or 3D Object
 
     iSfmObject
    [in]      Object on which Opening is to be created.
 
     oOpening
    [out]      Created Opening

   **Returns:** 
      `S_OK` if everything ran ok
 
 Example:
 
 This Example Creates Opening on the Plate using Sketch Mode. The Factory is retrieved from the Part.


   **Parameters:**

     iCategory
    [in]      Category of Opening
 
     iContourName
    [in]       Name of the Contour. To Get List of Available contour names ,please see CATIASfmOpeningContoursMgr
 
     iListContourParams
    [in]       List of Conotour Parameters for selected Contour
      For Setting these parameters,Please see CATIASfmOpeningContoursMgr
 
     iPosStrategyName
    [in]       Name of the Position Strategy.
      Legal Values:"CATSfmPosOffsetOffset","CATSfmPosHalfHeightOffset","CATSfmPosMidDistOffset","CATSfmPosMidDistMidDist","CATSfmPosHalfHeightMidDist"
      Please see CATIASfmPositioningStrategyManager
 
     iPositionStrategyParms
    [in ]       List of Parameters for Positioning the Contour. See CATIASfmStandardPosStrategyParameters
 
     ispTargetSfmObject
    [in ]      Object on which Opening will be created
 
     ospOpening
    [out]       Created Opening

   **Returns:** 
      `S_OK` if everything ran ok.

Example:

 This Creates Opening on the Plate using StandardOpening Mode.The Factory is retrieved from the Part


   **Parameters:**

     iPrtPart
    [in]      Part which contains the plate on which opening is to be created.
   
     iMgrName
    [in]       SfmOpeningContoursMgr: Use to Get Contour Manager.
      SfmPositioningStrategyManager: Use to Get Position Strategy Manager
   
     oSfmOpeningMgr
    [out]       Manager Object

   **Returns:** 
      `S_OK` if everything ran ok.

Example:

 This Example gets the Manager from Factory.


---
