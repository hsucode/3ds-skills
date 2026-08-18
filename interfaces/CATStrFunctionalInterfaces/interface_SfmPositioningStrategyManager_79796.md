# SfmPositioningStrategyManager (Object)

*** Gets CATIASfmPositioningStrategyManager.***  

Use this Manager to GetAvailablePositioningStrategies & GetPositioningStrategyParams.
 
 Example:
 
 Get the Manager from factory.

 ---

 ## Method Index
 
    [**GetAvailablePositioningStrategies**](#GetAvailablePositioningStrategies)
  Get The list of Available Position Strategies.
 
    [**GetPositioningStrategyParams**](#GetPositioningStrategyParams)
  Get The list of Available Position Strategies Parameters, depending on Strategy Name.

 ## Methods   

   **Parameters:**

     oListStrategyNames
    [out]      List of Strategies.

   **Returns:** 
      `S_OK` if everything ran ok
 
 Example:

 Gets Available Positoning Strategies from Position Strategy Manager.


   **Parameters:**

     iPosStrategyName
    [in]      Name of Strategy.
 
     oListPosParams
    [out]      List of parameters.

   **Returns:** 
      `S_OK` if everything ran ok
 
 Example:
 
 The Example Demonstrates how to get position strategy parameters for "CATSfmPosMidDistMidDist".


---
