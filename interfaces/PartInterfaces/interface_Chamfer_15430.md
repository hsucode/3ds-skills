# Chamfer (Object)

*** Represents the chamfer shape.***  

 A chamfer is made up of a list of geometrical elements
 to process, such as faces, and is defined using a couple of parameters,
 such as two lengthes, or a length and an angle.---

 ## Property Index
 
    [**Angle**](#Angle)
  Returns the chamfer angle.
 
    [**ElementsToChamfer**](#ElementsToChamfer)
  Returns the collection of geometrical elements to be chamfered.
 
    [**Length1**](#Length1)
  Returns the chamfer first length.
 
    [**Length2**](#Length2)
  Returns the chamfer second length.
 
    [**Mode**](#Mode)
  Returns or sets the chamfer definition mode.
 
    [**Orientation**](#Orientation)
  Returns or sets the chamfer orientation.
 
    [**Propagation**](#Propagation)
  Returns or sets the propagation mode of the geometrical elements
 to be chamfered.

 ## Method Index
 
    [**AddElementToChamfer**](#AddElementToChamfer)
  Adds a new geometrical element to be chamfered.
 
    [**WithdrawElementToChamfer**](#WithdrawElementToChamfer)
  Withdraws a geometrical element from those to be chamfered.

 ## Properties   

 **Example:**
 The following example returns in angle the angle of
 the firstChamfer chamfer:


 **Example:**
 The following example returns in list the list of elements
 of the firstChamfer chamfer:


 **Example:**
 The following example returns in length1 the first length of
 the firstChamfer chamfer:


 **Example:**
 The following example returns in length2 the second length
 of the firstChamfer chamfer:


 **Example:**
 The following example returns in mode how the parameters
 of the firstChamfer chamfer are defined, and then sets it
 to catTwoLengthChamfer:


 **Example:**
 The following example returns in orient the orientation mode
 of the firstChamfer chamfer, and then sets it to
 catReverseChamfer:


 **Example:**
 The following example returns in prop the propagation mode
 of the firstChamfer chamfer, and then sets it to
 catMinimalChamfer:


 ## Methods   

   **Parameters:**

     iElementToChamfer
      The new element to be chamfered  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds the new element element
 to be chamfered for the firstChamfer chamfer:


   **Parameters:**

     iElementToWithdraw
      The existing element to withdraw  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example withdraws an existing element element
 to be chamfered from the firstChamfer chamfer:


---
