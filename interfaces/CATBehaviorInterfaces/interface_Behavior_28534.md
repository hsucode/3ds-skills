# Behavior (Object)

*** Represents a behavior.***  

 **Role**: A behavior is a set of tasks performed on a technological object. It can be V5 command, CAA command, VBA command,
 external application or behavior defined into the BKT product.
 A behavior contains a set of variables: the inputs entered by the user and the outputs produced by the behavior.
 This interface manipulates the characteristics of a behavior: children behaviors, inputs/outputs and activity.---

 ## Property Index
 
    [**Behaviors**](#Behaviors)
  Returns the collection of children behaviors.

 ## Method Index
 
    [**Activate**](#Activate)
  Activates a behavior.
 
    [**Deactivate**](#Deactivate)
  Deactivates a behavior.
 
    [**GetInput**](#GetInput)
  Returns the value of one available input of the behavior.
 
    [**GetOutput**](#GetOutput)
  Returns the value of one available output of the behavior.
 
    [**PutOutput**](#PutOutput)
  Valuates an available output of the behavior.
 
    [**TestInput**](#TestInput)
  Tests if the behavior's input is set or not.
 
    [**TestOutput**](#TestOutput)
  Tests if the behavior's output is set or not.

 ## Properties   

 **Example:**
 
 This example retrieves in BehCollection the collection of
 Behaviors currently managed by a Behavior Beh.


 ## Methods   

 **Example:**
 
 This example activates a Behavior Beh.


 **Example:**
 
 This example deactivates a Behavior Beh.


   **Parameters:**

     pName
   	the name of the input

 **Example:**
 
 This example retrieves in BehParameter 
 the published input CATIAParameter Nb_Cylinder
 currently managed by a Behavior Beh.


   **Parameters:**

     pName
   	the name of the output

 **Example:**
 
 This example retrieves in BehPower 
 the published output CATIAParameter Power
 currently managed by a Behavior Beh.


   **Parameters:**

     pName
   	the name of the output
 
     oValue
   	the value of the output

 **Example:**
 
 This example assigns to the published CATIAParameter Power of a Behavior Beh.
 the value of BehPower 


   **Parameters:**

     pName
   	the name of the input

 **Example:**
 
 This example tests the existence of the value of
 the published CATIAParameter Nb_Cylinder
 currently managed by a Behavior Beh.


   **Parameters:**

     pName
   	the name of the output

 **Example:**
 
 This example tests the existence of the value of 
 the published CATIAParameter Power
 currently managed by a Behavior Beh.


---
