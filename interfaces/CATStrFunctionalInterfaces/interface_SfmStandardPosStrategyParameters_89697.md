# SfmStandardPosStrategyParameters (Object)

*** Sets the Required data for Positioning the Contour.***  

---

 ## Property Index
 
    [**Count**](#Count)
  Returns the count of reference elements.

 ## Method Index
 
    [**Item**](#Item)

    [**SetPosParamData**](#SetPosParamData)
     Sets the Position Parameter Data for different Strategies.

 ## Properties   

 ## Methods   

   **Parameters:**

     iPosStrategyName
    [in]        Legal Values: CATSfmPosOffsetOffset,CATSfmPosHalfHeightOffset,CATSfmPosMidDistOffset,CATSfmPosMidDistMidDist,CATSfmPosHalfHeightMidDist  
  
     iRotationAngle
    [in]        Enter Rotaion angle for Contour
  
     iUrefElem
    [in]        List of U reference Elements
      CATSfmPosOffsetOffset: This Strategy can take Multiple U References
      CATSfmPosHalfHeightOffset: This Strategy can take Multiple U References
      CATSfmPosMidDistOffset: This Strategy can take Multiple U References
      CATSfmPosMidDistMidDist: This strategy can take Multiple U References
      CATSfmPosHalfHeightMidDist: This strategy can take Multiple U References
  
     iUOffset
    [in]        Enter U Offset value
  
     iVrefElem
    [in]        List of V reference Elements
      CATSfmPosOffsetOffset: This Strategy can take only one V Reference
      CATSfmPosHalfHeightOffset: This Strategy does not take any V Reference
      CATSfmPosMidDistOffset: This Strategy can take only one V Reference
      CATSfmPosMidDistMidDist: This strategy can take only two V References
      CATSfmPosHalfHeightMidDist: This Strategy does not take any V Reference
  
     iVOffset
    [in]        Enter V Offset value

   **Returns:** 
           `S_OK` if everything ran ok.  

Example:

 This example sets the data required for Positioning the Contour for CATSfmPosMidDistMidDist in details. 
 

---
