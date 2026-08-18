# RenderingEnvironments (Object)

*** A collection of all the Rendering Environments objects.***  

---

 ## Method Index
 
    [**Add**](#Add)
  Adds a new environment to the environments collection.
 
    [**Item**](#Item)
  Returns an environment index in the environments collection.
 
    [**Remove**](#Remove)
  Removes a environment from the environments collection.
 
    [**RemoveAll**](#RemoveAll)
  Removes all environments.

 ## Methods   

   **Parameters:**

     iEnvironmentType
      The type of the environment to create choosen among:
   
     1 For cubical environment
     2 For spherical environment
     3 For cylindrical environment

   **Parameters:**

     iIndex
      The index of the environment to retrieve in the collection of environments.
   Compared with other collections, you cannot use the name of the
   environment as argument.

   **Returns:** 
    The retrieved environment 
 
 **Example:**
 
 The following example returns in MyEnvironment the sixth
 environment in a environment collection.
