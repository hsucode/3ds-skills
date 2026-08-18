# Mechanism (Object)

***  Interface to access the Mechanism object.***  

---

 ## Property Index
 
    [**Commands**](#Commands)
   Returns the collection of commands in the mechanism.
 
    [**FixedPart**](#FixedPart)
   Returns or sets the fixed part of the mechanism.
 
    [**Joints**](#Joints)
   Returns the collection of joints in the mechanism.
 
    [**NbCommands**](#NbCommands)
   Returns the number of commands in the mechanism.
 
    [**NbDof**](#NbDof)
   Returns the degree of freedom of the mechanism.
 
    [**NbJoints**](#NbJoints)
   Returns the number of joints in the mechanism.
 
    [**NbProducts**](#NbProducts)
   Returns the number of products (i.

 ## Method Index
 
    [**AddCommand**](#AddCommand)
   Adds a command in the mechanism, on a joint.
 
    [**AddJoint**](#AddJoint)
   Adds a joint in the mechanism.
 
    [**GetCommandValues**](#GetCommandValues)
  Allows to retrieve current state of the mechanism.
 
    [**GetProduct**](#GetProduct)
   Returns an item from the list of the products involved in the mechanism.
 
    [**GetProductMotion**](#GetProductMotion)
  Retrieves motion from initial state to current state for a part
 of the mechanism.
 
    [**PutCommandValues**](#PutCommandValues)
  Triggers immediate mechanism solving (motion is NOT applied to the model).
 
    [**PutCommandValuesWithMultiSteps**](#PutCommandValuesWithMultiSteps)
   Puts command values in given number of steps.
 
    [**ResetCmdValueToZero**](#ResetCmdValueToZero)
  Sets the command value to zero for the given command without disturbing part positions.
 
    [**Update**](#Update)
  Reassembles the mechanism after dimension changes in the parts.

 ## Properties   

   **Parameters:**

     oCommands
       The collection of commands.
 This property is read only because because list is aggregated in the Mechanism

   **Parameters:**

     oFixedPart
       The fixed part.

   **Parameters:**

     oJoints
       The collection of joints.
 This property is read only because because list is aggregated in the Mechanism

   **Parameters:**

     oNbCommands
       The number of commands.
 This property is read only because number depends on commands creation/destruction

   **Parameters:**

     oNbDof
       The degree of freedom.
 This property is read only because because it depends on joints and commands

   **Parameters:**

     oNbJoints
       The number of joints.
 This property is read only because number depends on joints creation/destruction

   **Parameters:**

     oNbProducts
       The number of products.
 This property is read only because number depends on joints creation/destruction

 ## Methods   

   **Parameters:**

     iCmdType
       The command type.
 
     iJoint
       The joint to be driven.
 
     oNewCommand
       The newly created command.

   **Parameters:**

     iJointType
       The joint type.
 
     iListElem
       The list of elements expected to locate the joint, depending on the type.
 
     oNewJoint
       The newly created joint.

   **Parameters:**

     ioCmdValues
       current command values

   **Parameters:**

     iIndex
       The index for the product.
 
     oProduct
       The product at that index.

   **Returns:** 
       HRESULT

   **Parameters:**

     iProduct
          The moving product
    
     ioMotion
          The motion matrix (12 real values, compatible with the Move object)

   **See also:** 

   **Parameters:**

     iCmdValues
       command values to be solved for

   **Parameters:**

     iCmdValues
       Array of target command values (position to achieve)
 
     inbSteps
       Number of steps in witch the target command value is to be reached.  
 **Legal values **
    inbSteps greater than 0   Number of step must be greater than zero.
 
     oStepReached
       Number of steps reached successfully.

   **Parameters:**

     iCommand
       The command to reset to zero
