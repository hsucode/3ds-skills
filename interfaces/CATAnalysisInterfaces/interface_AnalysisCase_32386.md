# AnalysisCase (Object)

*** Represent the analysis case object.***  

 **Role:** Interface designed to manage **Analysis Case behavior**.  

 In the Analysis document, an **Analysis Case** is the object  
 dedicated to define and manage the environment data necessary to run 
 a computation. This environment is made of sets.---

 ## Property Index
 
    [**AnalysisSets**](#AnalysisSets)
  Returns the analysis sets collection associated to the analysis case.

 ## Method Index
 
    [**AddSolution**](#AddSolution)
  Creates a Solution set defined by its type in the Case.
 
    [**Compute**](#Compute)
  Launch the computation (Update) of an analysis case.
 
    [**ComputeMeshOnly**](#ComputeMeshOnly)
  Launch the computation (Update) of an analysis case.

 ## Properties   

   **Returns:** 
    The collection of analysis sets. 
 **Example:**
 
 The following example retrieves the analysis sets collection  ListSets


 ## Methods   

   **Parameters:**

     iSolutionType
    The feature type of the solution set.   
 This is a user defined type corresponding to the kind of computation.
 For example "StaticSet"

   **Returns:** 
    oSolution The analysis set created. 
 **Example:**
 
 The following example create a solution set   ListSets


 **Example:**
 
 The following example launches the update of  MyCase


 **Example:**
 
 The following example launches the update of  MyCase


---
