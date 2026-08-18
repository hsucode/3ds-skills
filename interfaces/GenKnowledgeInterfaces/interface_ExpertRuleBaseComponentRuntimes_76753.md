# ExpertRuleBaseComponentRuntimes (Object)

*** Represents the collection of ExpertRuleBase (ExpertChecks, ExpertRules, and ExpertRuleSets) components.***  

 This collection
 can be seen flattened (with Item/Count) or hierarchised (with
 ShallowItem/ShallowCount).
 
 Be careful : the flattened view can be misleading. For instance,
 if there are two ExpertChecks with the same name, you will be
 able to access only **one** of them (with the methods
  and 
 )
---

 ## Method Index
 
    [**Item**](#Item)
  Returns a RuleBase component using its index or its name from the entire RuleBase collection.
 
    [**Remove**](#Remove)
  Removes an Expert component from the  Rule Base collection.
 
    [**ShallowCount**](#ShallowCount)
  Returns the number of **first-level-depth** objects in the collection.
 
    [**ShallowItem**](#ShallowItem)
  Returns a **first-level-depth** RuleBase component using its index or its name from the RuleBase collection.
 
    [**ShallowRemove**](#ShallowRemove)
  Removes an **first-level-depth** Expert component from the  Rule Base collection.

 ## Methods   

   **Parameters:**

     iIndex
      The index or the name of the Rule Base component to retrieve from
   the collection of Rule Base Components.
   As a numerics, this index is the rank of the Rule Base Component
   in the collection.
   The index of the first component in the collection is 1, and
   the index of the last component is Count.
   As a string, it is the name you assigned to the component using
   the 

 property or when creating the component. 
   **Returns:** 
    The retrieved Rule base component. 
 
 **Example:**
 
 This example retrieves the last component in a RuleSet
 collection. 


   **Parameters:**

     iIndex
    The index or the name of the component to retrieve from
 the collection.
 As a numerics, this index is the rank of the expert component
 in the collection.
 The index of the first component in the collection is 1, and
 the index of the last component is Count.
 As a string, it is the name you assigned to the component using
 the 

 property or when creating the Expert component. 
 **Example:**
 
 This example removes the Expert component named density from
 the relations collection.


 **Example:**
 
 This example retrieves in  ObjectNumber the number of objects
 currently gathered in MyCollection.


   **Parameters:**

     iIndex
      The index or the name of the Rule Base component to retrieve from
   the collection of Rule Base Components.
   As a numerics, this index is the rank of the Rule Base Component
   in the collection.
   The index of the first component in the collection is 1, and
   the index of the last component is ShallowCount.
   As a string, it is the name you assigned to the component using
   the 

 property or when creating the component. 
   **Returns:** 
    The retrieved Rule base component. 
 
 **Example:**
 
 This example retrieves the last component in a RuleSet
 collection. 


   **Parameters:**

     iIndex
    The index or the name of the component to retrieve from
 the collection.
 As a numerics, this index is the rank of the expert component
 in the collection.
 The index of the first component in the collection is 1, and
 the index of the last component is ShallowCount.
 As a string, it is the name you assigned to the component using
 the 

 property or when creating the Expert component. 
 **Example:**
 
 This example removes the Expert component named density from
 the relations collection.


---
