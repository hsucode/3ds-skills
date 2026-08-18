# ExpertRuleSet (Object)

*** Represents the ExpertRuleSet object which is the editable part of a RuleSet or a RuleBase.***  

 The following example shows how to access the RuleSet of the rule Base RB1

""---

 ## Method Index
 
    [**CreateCheck**](#CreateCheck)
  Creates a check and adds it to the RuleSet.
 
    [**CreateRule**](#CreateRule)
  Creates a rule and adds it to the RuleSet.
 
    [**CreateRuleSet**](#CreateRuleSet)
  Creates a RuleSet and adds it to the RuleSet.

 ## Methods   

   **Parameters:**

     iName
       The check name
 
     iCheckVariables
       define variables of the check.
 
     iCheckBody
       The check definition
 
     iRuleSet
       The ruleset name where the check is to be aggregated.
    If this macro is used from the RuleSet where we want to create the check, the param
    must be equal to value : "".

   **Returns:** 
    The created check

 **Example:**
 
 This example creates the SolidActivity check
 and adds it to the newly created RuleSet.1 RuleSet then
 creates the HoleActivity check
 and adds it to the newly created RuleSet.2 RuleSet


   **Parameters:**

     iName
       The rule name
 
     iRuleVariables
       define variables of the rule.
 
     iRuleBody
       The check definition
 
     iRuleSet
       The RuleSet name where this rule aggregated.
    If this macro is used from the ruleset where we want to aggregate the rule, the param
    must be equal to value : "".

   **Returns:** 
    The created rule
 
 **Example:**
 
 This example creates the DesactivateIfActivatedOnSolid rule
 and adds it to the newly created RuleSet.1 RuleSet then creates the 
 DesactivateIfActivatedOnHole rule and adds it to the newly created RuleSet.2
 RuleSet


   **Parameters:**

     iName
       The ruleset name
 
     iRuleSet
       The ruleset name where this ruleset is to be aggregated.
    If this macro is used from the ruleset or the rulebase where we want to aggregate
    the ruleset, the param must be equal to value : "".

   **Returns:** 
    The created ruleset
 
 **Example:**
 
 This example, firstly, creates the RuleSet.1 RuleSet
 and adds it to the newly created RuleBase. Secondly, it creates RuleSet.2 RuleSet 
 and adds it to the ruleset RuleSet.1


---
