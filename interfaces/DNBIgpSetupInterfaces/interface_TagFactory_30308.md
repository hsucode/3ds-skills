# TagFactory (Object)

*** Interface representing Tag factory.***  

 **Role**: This allows the creation of a Tag

The following code snippet can be used to obtain a TagFactory from a selected TagGroup 

""---

 ## Method Index
 
    [**CreateTag**](#CreateTag)
  Creates a Tag.

 ## Methods   

   **Parameters:**

     iTagName
        Name of the Tag to be created.
 
     oTag
        Newly created Tag.

   **Returns:** 
     An HRESULT.
  **Legal values**:
  
    S_OK
    Action is successfully created
        and the interface pointer is successfully returned
    E_FAIL 
    Action was successfully created,
        but the interface query failed
    E_NOINTERFACE 
    Action was successfully created,
        but the it doesn't implement the requested interface
    E_OUTOFMEMORY 
    The component allocation failed

   Example:  


---
