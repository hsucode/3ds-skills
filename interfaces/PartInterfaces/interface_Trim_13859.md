# Trim (Object)

*** Represents the Trim, or union trim boolean operation.***  

 It is performed between a body and the current shape.---

 ## Method Index
 
    [**AddFaceToKeep**](#AddFaceToKeep)
  Adds a new face to be kept (if face is not divided by operation).
 
    [**AddFaceToKeep2**](#AddFaceToKeep2)
  Adds a new face to be kept (if face is divided by operation).
 
    [**AddFaceToRemove**](#AddFaceToRemove)
  Adds a new face to be Removed (if face not divided by operation).
 
    [**AddFaceToRemove2**](#AddFaceToRemove2)
  Adds a new face to be Removed (if face is divided by operation).
 
    [**WithdrawFaceToKeep**](#WithdrawFaceToKeep)
  Withdraws an existing Kept face (if face is not divided by operation) .
 
    [**WithdrawFaceToKeep2**](#WithdrawFaceToKeep2)
  Withdraws an existing Kept face (if face is divided by operation).
 
    [**WithdrawFaceToRemove**](#WithdrawFaceToRemove)
  Withdraws an existing Removed face (if face not divided by operation).
 
    [**WithdrawFaceToRemove2**](#WithdrawFaceToRemove2)
  Withdraws an existing Removed face (if face is divided by operation).

 ## Methods   

   **Parameters:**

     iFaceToKeep
      The new face to process  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds the new face face
 to Keep for the Trim firstTrim:


   **Parameters:**

     iFaceToKeep
      The new face to process  

 The following 

 object is supported:  
. 
     iFaceAdjacentForKeep
      An adjacent face of iFaceToKeep belonging to the other operand  

 The following 
 object is supported:  
. 
 
 **Example:**
 The following example adds the new face face
 to Keep for the Trim firstTrim:


   **Parameters:**

     iFaceToRemove
      The new face to process  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example adds the new face face
 to Remove for the Trim firstTrim:


   **Parameters:**

     iFaceToRemove
      The new face to process  

 The following 

 object is supported:  
. 
     iFaceAdjacentForRemove
      An adjacent face of iFaceToRemove belonging to the other operand  

 The following 
 object is supported:  
. 
 
 **Example:**
 The following example adds the new face face
 to Remove for the Trim firstTrim:


   **Parameters:**

     iFaceToWithdraw
      The face to withdraw  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example withdraws the existing face Kept
 face from the Trim firstTrim:


   **Parameters:**

     iFaceToWithdraw
      The face to withdraw  

 The following 

 object is supported:  
. 
     iFaceAdjacentForKeep
      An adjacent face of iFaceToKeep belonging to the other operand  

 The following 
 object is supported:  
. 
 
 **Example:**
 The following example withdraws the existing face Kept
 face from the Trim firstTrim:


   **Parameters:**

     iFaceToWithdraw
      The face to withdraw  

 The following 

 object is supported:  
. 
 
 **Example:**
 The following example withdraws the existing face Removed
 face from the Trim firstTrim:


   **Parameters:**

     iFaceToWithdraw
      The face to withdraw  

 The following 

 object is supported:  
. 
     iFaceAdjacentForRemove
      An adjacent face of iFaceToRemove belonging to the other operand  

 The following 
 object is supported:  
. 
 
 **Example:**
 The following example withdraws the existing face Removed
 face from the Trim firstTrim:


---
