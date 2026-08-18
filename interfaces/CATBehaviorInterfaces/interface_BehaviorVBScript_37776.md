# BehaviorVBScript (Object)

*** Represents the VBScript behavior.***  

 **Role**: The VB script behavior is  designed to run a VBScript (or catvbs files) or to reference a VBA project.
 This interface derives from  and enables the manipulation of the internal variables of the VBScript behavior.
---

 ## Method Index
 
    [**Cancel**](#Cancel)
  Inform Client VB has Failed & Has Not operated.
 
    [**Done**](#Done)
  Inform Client VB has Successfully Finished.
 
    [**GetInternal**](#GetInternal)
  Returns one available io of the behavior.
 
    [**PutInternal**](#PutInternal)
  provide output of one available io of the behavior.
 
    [**Start**](#Start)
  Inform Client VB has Started.
 
    [**Suspend**](#Suspend)
  Inform Client VB has not completly finished the task and has to be called later on
 
 **Example:**

    [**TestInternal**](#TestInternal)
  Test for one available output of the behavior.

 ## Methods   

 **Example:**

   **Deprecated:** 
    V5R15 (Not needed)

 **Example:**

   **Deprecated:** 
    V5R15 (Not needed)

 **Example:**
 
 This example retrieves in BehParameter 
 the internal parameter CATIAReference XXX 
 currently managed by a Behavior Beh.


 **Example:**
 
 This example assign the BehParameter containing a CATIAReference 
 to the internal parameter XXX
 currently managed by a Behavior Beh.


 **Example:**

   **Deprecated:** 
    V5R15 (Not needed)

 **Example:**

   **Deprecated:** 
    V5R15 (Not needed)

 **Example:**
 
 This example test for the value existance of 
 an internal parameter XXX that may contain or not a CATIAReference
 currently managed by a Behavior Beh.


---
