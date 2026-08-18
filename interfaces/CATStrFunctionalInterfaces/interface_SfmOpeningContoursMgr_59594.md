# SfmOpeningContoursMgr (Object)

*** Gets CATIASfmOpeningContoursMgr.***  

Use this manager to GetAvailableStdOpeningContours & GetStdOpeningContourParams.
 
 Example:

 Retrives the Manager from factory

 ---

 ## Method Index
 
    [**GetAvailableStdOpeningContours**](#GetAvailableStdOpeningContours)
  Get The list of Available Contours.
 
    [**GetStdOpeningContourParams**](#GetStdOpeningContourParams)
  Get The list of Parameters for a selected Contour Name.

 ## Methods   

   **Parameters:**

     oListContourNames
    [out]      Available Contour names

   **Returns:** 
      `S_OK` if everything ran ok
 
 Example:

 The Example demonstrates how to see available contours. Choose the required contour from the list.


   **Parameters:**

     iContourName
    [in]      Contour names for which parameters need to be set.
 
     oListCkeParms
    [out]      List of Parameters.

   **Returns:** 
      `S_OK` if everything ran ok
 
 Example:

 The Example demonstartes what parameters are required to be set for a chosen contour.Here "Sfm_Rect" is the chosen contour.


---
