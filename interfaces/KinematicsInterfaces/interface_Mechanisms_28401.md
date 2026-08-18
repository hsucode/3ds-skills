# Mechanisms (Object)

***   A collection of all Mechanism entities currently managed by the application.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Creates a new Mechanism and adds it to the Mechanisms collection.
 
    [**Item**](#Item)
  Returns a Mechanism using its index or its name from the Mechanisms collection.
 
    [**Remove**](#Remove)
  Removes a Mechanism from the Mechanisms collection.

 ## Methods   

   **Returns:** 
       The created Mechanism
 
    **Example:**
    
    This example creates a new Mechanism
    in the TheMechanisms collection.


   **Parameters:**

     iIndex
      The index or the name of the Mechanism to retrieve from
   the collection of Mechanisms.
   As a numerics, this index is the rank of the Mechanism
   in the collection.
   The index of the first Mechanism in the collection is 1, and
   the index of the last Mechanism is Count.
   As a string, it is the name you assigned to the Mechanism using
   the 

 property. 
   **Returns:** 
    The retrieved Mechanism 
 **Example:**
 
 This example returns in ThisMechanism the third Mechanism
 in the collection, and in ThatMechanism the Mechanism named
 MyMechanism.


   **Parameters:**

     iIndex
       The index or the name of the Mechanism to retrieve from the collection of mechanisms.
    As a numerics, this index is the rank of the Mechanism in the collection.
    The index of the first Mechanism in the collection is 1, and
    the index of the last Mechanism is Count.
    As a string, it is the name you assigned to the Mechanism.

   **Returns:** 
       Nothing
 
    **Example:**
    
    The following example removes the tenth Mechanism and the Mechanism named
    MechanismTwo from the TheMechanisms collection.


---
