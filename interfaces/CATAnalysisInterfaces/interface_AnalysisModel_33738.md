# AnalysisModel (Object)

***   Represent the  analysis model object.***  

 **Role**: In the analysis document, an analysis model is the object
 dedicated to set and manage all the required data for the discretization 
 and idealization of a Finite Element model.   

 This object gives access to:
 
 -  A collection of AnalysisCase.
 -  A collection of AnalysisSets (All the input sets like properties, groups).
 -  A AnalysisPostManager object for reporting.
 ---

 ## Property Index
 
    [**AdaptivityManager**](#AdaptivityManager)
  Returns the AdaptivityManager defined on the analysis model.
 
    [**AnalysisCases**](#AnalysisCases)
  Returns the collection of analysis cases defined on the analysis model.
 
    [**AnalysisSets**](#AnalysisSets)
  Returns the analysis sets collection associated with a analysis model.
 
    [**MeshManager**](#MeshManager)
  Returns the MeshManager defined on the analysis model.
 
    [**PostManager**](#PostManager)
  Returns the Postprocessing  manager defined on the analysis model.

 ## Method Index
 
    [**RunTransition**](#RunTransition)
  Apply a transition to the analysis model.

 ## Properties   

   **Returns:** 
    a CATIAAnalysisAdaptivityManager.

   **Returns:** 
    oAnalysisCases Collection of cases.

   **Returns:** 
    a collection of  CATIAAnalysisSets.

   **Returns:** 
    a CATIAAnalysisMeshManager.

   **Returns:** 
    oPostManager the AnalysisPostManager Object.

 ## Methods   

   **Parameters:**

     Transition
    name.

---
