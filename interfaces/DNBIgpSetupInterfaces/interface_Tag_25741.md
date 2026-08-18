# Tag (Object)

*** Interface representing a Tag.***  

 **Role**: This interface is used to work with Tag.

The following code snippet can be used to obtain a Tag from a selected Product 

""---

 ## Method Index
 
    [**GetName**](#GetName)
    Retreives name of the Tag.
 
    [**GetType**](#GetType)
    Get Frame Type of the Tag by Name.
 
    [**GetXYZ**](#GetXYZ)
    Gets the Position(X, Y, Z) of the Tag.
 
    [**GetYPR**](#GetYPR)
    Gets the Orientation (Y, P, R) of the Tag.
 
    [**SetName**](#SetName)
    Sets name of the Tag.
 
    [**SetType**](#SetType)
    Sets Frame Type of the Tag by Name.
 
    [**SetXYZ**](#SetXYZ)
    Sets the Position(X, Y, Z) of the Tag.
 
    [**SetYPR**](#SetYPR)
    Sets the Orientation (Y, P, R) of the Tag.

 ## Methods   

   **Parameters:**

     oTagName
        Name of the Tag.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   Example:  


   **Parameters:**

     oFrameName
        Name of the Required Frame.

   **Legal values** : Returned tag frame by Name is either :
   
   Manufacturing,
   Design,
   Tool,
   Base,
   Custom

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   Example:  


   **Parameters:**

     ioXYZ
         The underlying Tag position.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   Example:  


   **Parameters:**

     ioYPR
         The underlying Tag orientation.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   Example:  


   **Parameters:**

     iTagName
        Name of the Tag.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   Example:  


   **Parameters:**

     iFrameName
        Name of the Required Frame.

   **Legal values** : Tag frame can be set by name to either :
   
   Manufacturing,
   Design,
   Tool,
   Base,
   Custom

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   Example:  


   **Parameters:**

     iX
         The X value of the position
   
     iY
         The Y value of the position
   
     iZ
         The Z value of the position

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   Example:  


   **Parameters:**

     iY
         The yaw value of the oreintation
   
     iP
         The pitch value of the orientation
   
     iR
         The roll value of the orientation

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   Example:  


---
