# ExpertRuleBaseComponentRuntime (Object)

*** Represents a rule base component in a ruleset.***  

---

 ## Property Index
 
    [**Comment**](#Comment)
  Returns or sets the comment of a rulebase component.

 ## Method Index
 
    [**AccurateType**](#AccurateType)
  Returns as a string the type of component.
 
    [**Activate**](#Activate)
  Activates the RuleBaseComponent.
 
    [**Deactivate**](#Deactivate)
  Desactivates the RuleBaseComponent.
 
    [**IsUseOnly**](#IsUseOnly)
  Retrieves the use-only status of the component.
 
    [**Isactivate**](#Isactivate)
  Tells if the RuleBaseComponent is active.
 
    [**Parse**](#Parse)
  Syntactically analyses (ie parses) the component.
 
    [**SetUseOnly**](#SetUseOnly)
  Prevents any access to the component for reading or deleting.

 ## Properties   

 ## Methods   

   **Returns:** 
    Type name of the rule base component

 **Example:**
 
 This example activates the SolidActivity ExpertCheck:


 **Example:**
 
 This example Desactivates the SolidActivity ExpertCheck:


   **Returns:** 
    Use only status of the component

 **Example:**
 
 This example tells if the SolidActivity ExpertCheck is active :


   **Returns:** 
    Activity of the rule base component

   **Returns:** 
    Empty string if the parse is correct, otherwise comments on the errors
