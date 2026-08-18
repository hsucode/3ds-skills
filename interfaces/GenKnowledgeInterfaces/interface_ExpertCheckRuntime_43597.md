# ExpertCheckRuntime (Object)

*** Runtime part of a check.***  

 The following example shows how to access the Check check1
 from an existing RuleSet RS1 of the RuleBase RB1.

 
   **See also:** 
   , 

---

 ## Property Index
 
    [**AutomaticCorrect**](#AutomaticCorrect)
  Returns or sets the status of the automatic correction facility.
 
    [**CheckEdition**](#CheckEdition)
  Returns the editable object corresponding to this check.
 
    [**CorrectFunction**](#CorrectFunction)
  Returns or sets the body to be called in order to correct the check.
 
    [**CorrectFunctionComment**](#CorrectFunctionComment)
  Returns or sets the comment of the correct function of the check.
 
    [**CorrectFunctionType**](#CorrectFunctionType)
  Returns or sets the type of the body to be called in order to correct the check.
 
    [**Failures**](#Failures)
  Returns the list of the tuples that don't satisfy this check.
 
    [**Help**](#Help)
  Returns or sets the contextual help of the check object.
 
    [**Justification**](#Justification)
  Returns or sets the reason why the check was overridden.
 
    [**Priority**](#Priority)
  Returns or sets the priority of the check.
 
    [**Succeeds**](#Succeeds)
  Returns the list of the tuples that satisfy this check.

 ## Method Index
 
    [**Correct**](#Correct)
  Applies the "correction" function on failed elements.
 
    [**Highlight**](#Highlight)
  Highlights the Failures on the check.
 
    [**Status**](#Status)
  Returns the Status of the check.

 ## Properties   

 **Example:**
 

 ## Methods   

 **Example:**
 

   **Returns:** 
      1=OK, 0=KO.

---
