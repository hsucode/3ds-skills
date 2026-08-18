# DNB3DStateManagement (Object)

*** Interface representing the 3D State Management in the CATDocument.***  

 **Role**: Provides access the C++ interfaces DNBIState, DNBIStateMgt
 to create and manage the 3D States.

---

 ## Method Index
 
    [**Create3DState**](#Create3DState)
    Creates a 3D State object

    [**Delete3DState**](#Delete3DState)
    Deletes the specified state object

    [**Get3DState**](#Get3DState)
    Returns the 3D State object given its name and the object(Resource/MA/Product.
 
    [**GetNumberOf3DStates**](#GetNumberOf3DStates)
    Returns the number of 3D State objects in the process document

    [**GetNumberOf3DStatesOnObject**](#GetNumberOf3DStatesOnObject)
    Returns the number of 3D State objects on a given object(Resource/MA/Product.
 
    [**GetNumberof3DStatesInActivity**](#GetNumberof3DStatesInActivity)
    Returns the number of 3D states assigned to the given activity, based 
  on the condition on which the activity has been assigned to the 3D state.
 
    [**List3DStatesInActivity**](#List3DStatesInActivity)
    Returns the list of 3D states assigned to the given activity, based 
  on the condition on which the activity has been assigned to the 3D state.
 
    [**ListAll3DStates**](#ListAll3DStates)
    Returns the list of all 3D State objects in the process document

    [**ListAll3DStatesOnObject**](#ListAll3DStatesOnObject)
    Returns the list of all 3D State objects on a given object(Resource/MA/Product.

 ## Methods   

   **Parameters:**

     iStateName
       The name of the 3D State to be created.
  
     iObject
       The object(Resource/MA/Product..)on which the state is to be created
  
     iListDefn
       The definition list(an existing 3D State/3D Position) on which the 
    new state is to be created

   **Returns:** 
    oState    The 3D State object created.
 
 **Example:**
 
 For example, Creating a 3D State with the name "My NewState" on the already existing 
 3D State "My State".


   **Parameters:**

     iState
       The 3D State object to be deleted.
 
 **Example:**
 

   **Parameters:**

     iObject
       The object(Resource/MA/Product..), on which the state is created.
  
     iStateName
       The name of the 3D State.

   **Returns:** 
    oState    The 3D States object.
 
 **Example:**
 

   **Returns:** 
    numberOfStates    The number of 3D States in the current document.
 
 **Example:**
 

   **Parameters:**

     iObject
       The object(Resource/MA/Product..), whose states are to be listed.

   **Returns:** 
    numberOfStates    The number of 3D States created on iObjec.
 
 **Example:**
 

   **Parameters:**

     iProcess
       The activity whose states are to be listed.
  
     iConditionType
       The type of assignment that has been made i.e., the condition on which
    the state(s) have been assigned to the given activity.
    iConditionType could be one of "Begin Condition", "End Condition", "3D Context" or "All"

   **Returns:** 
    oNumStates    The number of 3D States that have been assigned to the given activity.
 
 **Example:**
 

   **Parameters:**

     iProcess
       The activity whose states are to be listed.
  
     iConditionType
       The type of assignment that has been made i.e., the condition on which
    the state(s) have been assigned to the given activity.
    iConditionType could be one of "Begin Condition", "End Condition", "3D Context" or "All"

   **Returns:** 
    oStates    The list of 3D States that have been assigned to the given activity.
 
 **Example:**
 

   **Returns:** 
    oListStates    The list of all 3D States in the current document.
 
 **Example:**
 

   **Parameters:**

     iObject
       The object(Resource/MA/Product..), whose states are to be listed.

   **Returns:** 
    oListStates    The list of all 3D States created on iObject.
 
 **Example:**
 

---
