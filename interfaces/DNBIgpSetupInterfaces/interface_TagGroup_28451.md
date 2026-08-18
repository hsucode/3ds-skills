# TagGroup (Object)

*** Interface representing a TagGroup.***  

 **Role**: This interface is used to work with TagGroup which consists of a
 list of Tags.

The following code snippet can be used to obtain a TagGroup from a selected Product 

""---

 ## Method Index
 
    [**CreateTag**](#CreateTag)
  Creates a Tag

    [**DeleteTag**](#DeleteTag)
  Deletes a Tag

    [**GetOwner**](#GetOwner)
  Retrieves the name of the owner of this TagGroup.
 
    [**GetTag**](#GetTag)
  Returns a Tag by Index.
 
    [**GetTagList**](#GetTagList)
  Gets the List of names of Tags

 ## Methods   

   **Parameters:**

     oTag
        Newly created Tag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   Example:  


   **Parameters:**

     ioTag
        Tag to be deleted

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   Example:  


   **Parameters:**

     ioParentProduct
      Name of the owner of this TagGroup.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   Example:  


   **Parameters:**

     index
        Index of the required Tag.
 
     oTag
        Returned Tag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   Example:  


   **Parameters:**

     ioTagList
        Underlying List of Tag names.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   Example:  


---
