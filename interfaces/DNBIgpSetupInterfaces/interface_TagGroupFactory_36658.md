# TagGroupFactory (Object)

*** Interface representing TagGroup factory.***  

 **Role**: This allows the creation of a TagGroup

The following code snippet can be used to obtain a TagGroupFactory from a selected Product 

""---

 ## Method Index
 
    [**CopyTagGroup**](#CopyTagGroup)
  Copies a TagGroup to a new Product 

    [**CreateTagGroup**](#CreateTagGroup)
  Creates a TagGroup.
 
    [**CreateTagGroupInDoc**](#CreateTagGroupInDoc)
  Creates a TagGroup with the given name in the document.
 
    [**DeleteTagGroup**](#DeleteTagGroup)
  Deletes a TagGroup

    [**ReparentTagGroup**](#ReparentTagGroup)
  Reparents a TagGroup

 ## Methods   

   **Parameters:**

     iTagGroup
        TagGroup to be copied.
 
     ioTagGroup
        The TagGroup to which iTagGroup gets copied

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds        
 - E_FAIL otherwise .

   Example:  


   **Parameters:**

     iTagGroupName
        Name of the TagGroup to be created.
 
     iModifyReference
        Modify reference or modify locally.
 
     iProduct
        Reference product.
 
     oTagGroup
        Created TagGroup.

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


   **Parameters:**

     iTagGroupName
        Name of the TagGroup to be created.
 
     oTagGroup
        Created TagGroup.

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


   **Parameters:**

     iTagGroup
        TagGroup to be deleted

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   Example:  


   **Parameters:**

     iTagGroup
        TagGroup to be reparented.
 
     ioProduct
        The Product to which the TagGroup gets reparented
 
     iModifyReference
        Modify reference or modify locally.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds        
 - E_FAIL otherwise .

   Example:  


---
