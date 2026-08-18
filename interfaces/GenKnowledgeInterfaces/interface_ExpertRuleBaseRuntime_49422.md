# ExpertRuleBaseRuntime (Object)

*** Represents the Runtime part of the RuleBase.***  

 The following example shows how to create the Rule Base RB1
 from a newly created part document: 

 
   **See also:** 

---

 ## Property Index
 
    [**ReportDescriptionLength**](#ReportDescriptionLength)
  Returns or sets the Report Description Length (For Text option only).
 
    [**ReportOutPutFormat**](#ReportOutPutFormat)
  Returns or sets the Report OutPut Format.
 
    [**ReportPath**](#ReportPath)
  Returns or sets the Report output path.
 
    [**ReportShowResult**](#ReportShowResult)
  Returns or sets the option for sorting the report.
 
    [**RuleBaseEdition**](#RuleBaseEdition)
  Returns the editable object corresponding to this rulebase.
 
    [**RuleSet**](#RuleSet)
  Returns the Set linked to the RuleBase.
 
    [**SolveType**](#SolveType)
  Returns or sets the solve option.
 
    [**TextVisualization**](#TextVisualization)
  Returns or sets the Report option for visualization.

 ## Method Index
 
    [**AccurateType**](#AccurateType)
  Returns as a string the type of component.
 
    [**AddFact**](#AddFact)
  Adds new fact to the rule base resolution.
 
    [**AddRootOfFacts**](#AddRootOfFacts)
  Adds a new root of facts to the rule base.
 
    [**Deduce**](#Deduce)
  Launch a Forward chaining Solve on the current RuleBase.
 
    [**Fingerprint**](#Fingerprint)
  Returns the Fingerprint information.
 
    [**GetNumberOfRootsOfFacts**](#GetNumberOfRootsOfFacts)
  Retrieves the number of roots of facts of the rule base.
 
    [**GetRootsOfFacts**](#GetRootsOfFacts)
  Retrieves all the roots of facts from the rule base.
 
    [**Import**](#Import)
  Import from RuleSet.
 
    [**ImportFromFile**](#ImportFromFile)
  Import from file.
 
    [**ImportWithLink**](#ImportWithLink)
  Import with link to a document.
 
    [**RemoveRootOfFacts**](#RemoveRootOfFacts)
  Removes a root of facts from the rule base.
 
    [**Report**](#Report)
  Launch a Report.
 
    [**SynchronizeStatus**](#SynchronizeStatus)
  Returns the Synchronize information.

 ## Properties   

 **Example:**
 

 ## Methods   

   **Returns:** 
    A string among ("ExpertRuleBase", "ExpertRuleBaseRuntime")

   **Parameters:**

     iFact
    Fact to be added

 **Example:**
 

   **Parameters:**

     iRootFacts
    root of facts to be added.

 **Example:**
 

 **Example:**
 

   **Returns:** 
    Fingerprint information

   **Returns:** 
    Number of roots of facts.

   **Parameters:**

     oRootsOfFacts
    array of roots of facts.

   **Parameters:**

     iRuleSet
    CATIAExpertRuleSet : the RuleSet user want to import. 
 
     iForce
    Boolean : if True (= 1), then if imported rules allready exist in target document, rules of target document are replaced.

 **Example:**
 

   **Parameters:**

     iPath
    CATBSTR : the path of the document user want to import. 
 
     iForce
    Boolean : if True (= 1), then if imported rules allready exist in target document, rules of target document are replaced.
 if False (= 0), then if imported rules allready exist in target document,
 rules of imported document are ignored.* 
 
 **Example:**
 

   **Parameters:**

     iRoot
    CATIABase : the root user want to import into. 
 
     iForce
    Boolean : if True (= 1), then if imported rules allready exist in target document, rules of target document are replaced.
 if False (= 0), then if imported rules allready exist in target document,
 rules of imported document are ignored.* 
 
 **Example:**
 

   **Parameters:**

     iRootFacts
    root of facts to be removed.

   **Parameters:**

     reallyStartBrowser
    Boolean : if True (= 1), then the browser is started on the report

 **Example:**
 

 **Example:**
 

   **Returns:** 
    Synchronize status

---
