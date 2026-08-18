# AnalysisManager (Object)

*** Represents the root object inside an analysis document.***  

 It aggregates all the objects making up an analysis document.---

 ## Property Index
 
    [**AnalysisModels**](#AnalysisModels)
  Returns the analysis model collection from the current analysis manager.
 
    [**AnalysisSets**](#AnalysisSets)
  Returns the analysis sets collection associated with an analysis manager.
 
    [**LinkedDocuments**](#LinkedDocuments)
  Returns the collection containing the documents linked to analysis document.
 
    [**Parameters**](#Parameters)
  Returns the collection object containing the analysis parameters.
 
    [**Relations**](#Relations)
  Returns the collection object containing the analysis relations.

 ## Method Index
 
    [**CreateReferenceFromGeometry**](#CreateReferenceFromGeometry)
  Creates a reference from a geometry.
 
    [**CreateReferenceFromObject**](#CreateReferenceFromObject)
  Creates a reference from an analysis object.
 
    [**Import**](#Import)
  Import an existing document in an analysis document .
 
    [**ImportDefineFile**](#ImportDefineFile)
  Import an existing document in an analysis document.
 
    [**ImportFile**](#ImportFile)
  Import an existing document in an analysis document.

 ## Properties   

 **Example:**
 The following example returns from RootAnalysis the root analysis
 object of the active document, assumed to be an Analysis document, the 
 collection of analysis models.


   **Returns:** 
    a collection of  CATIAAnalysisSets.

 **Example:**
 The following example returns in documents the linked documents
 of the AnalysisDocument :


 **Example:**
 The following example returns in params the parameters
 of the RootAnalysis from the AnalysisDocument document:


 **Example:**
 The following example returns in relation the relations
 of the RootAnalysis from the AnalysisDocument document:


 ## Methods   

   **Parameters:**

     iProduct
    The product of the geometry to be referenced that defines the instance of the geometry. 
     iGeometry
    The geometry to be referenced. As a reference, it can be an CATIABoundary object of a mechanical feature. 

   **Returns:** 
    a reference of the couple (iProduct, iGeometry).

   **Parameters:**

     iObject
      The analysis object to be referenced.
   It can be an AnalysisEntity or an AnalysisSet

   **Returns:** 
    The reference to the object.

 **Example:**
 The following example imports an opened CATPart document 


 **Example:**
 The following example imports an CATPart document stored as FileToOpen file.
 This example is also use the CATAnalysisImport Object. This object allow to import Part, Product or Analysis documents.
 As of today no parameters are mandatory for this object.


   **Deprecated:** 
    V5R15 use ImportDefineFile instead.
 This document can of any type that implement the CATISamImportDefine interface.

 **Example:**
 The following example imports an CATPart document stored as FileToOpen file.


---
