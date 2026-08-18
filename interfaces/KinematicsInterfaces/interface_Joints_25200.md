# Joints (Object)

***   A collection of all Joint entities currently managed by the application.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Create a new Joint and adds it to the Joints collection.
 
    [**Item**](#Item)
  Returns a Joint using its index or its name from the Joints collection.
 
    [**Remove**](#Remove)
  Remove a Joint from the Joints collection.

 ## Methods   

   **Returns:** 
       The created Joint
 
    **Example:**
    
    This example creates a new Joint
    in the TheJoints collection.


   **Parameters:**

     iIndex
      The index or the name of the Joint to retrieve from
   the collection of Joints.
   As a numerics, this index is the rank of the Joint
   in the collection.
   The index of the first Joint in the collection is 1, and
   the index of the last Joint is Count.
   As a string, it is the name you assigned to the Joint using
   the 

 property. 
   **Returns:** 
    The retrieved Joint 
 **Example:**
 
 This example returns in ThisJoint the third Joint
 in the collection, and in ThatJoint the Joint named
 MyJoint.


   **Parameters:**

     iIndex
       The index or the name of the Joint to retrieve from the collection of Joints.
    As a numerics, this index is the rank of the Joint in the collection.
    The index of the first Joint in the collection is 1, and
    the index of the last Joint is Count.
    As a string, it is the name you assigned to the Joint.

   **Returns:** 
       Nothing
 
    **Example:**
    
    The following example removes the tenth Joint and the Joint named
    JointTwo from the TheJoints collection.


---
