# AMPTag (Object)

***		  This interface provides the methods to handle the feature AMPTag.***  

 **DESCRIPTION :**

 AMP generates finally a RobotTask with Operations/RobotMotions( having attributes ) and a set of tags( seam ).
 RobotTask with Operations/RobotMotions( having attributes ) and the set of tags have information. 
 For example each tag has the information regarding XYZYPR values. RobotMotions have information regarding weld speed etc.
 The current implementation of AMP is such that these information are first populated in AMPTags. 
 The list of AMPTags is put in an AMPPath. When AMP is nearing its� end of execution, tags and RobotTask 
 with appropriate Operations/RobotMotions are created and populated with these information by retrieving it from the 
 AMPTags( For each Operation/RobotMotion and tag there is a corresponding AMPTag from which these information are retrieved ).
 AMPTags are non-persistent and they are just intermediate buffers for holding these information. 
 Through the ability  of executing VB script file by embedding the call to it through the �Execute� keyword, these AMPTags
 are made available to the user for further customization of these information. 
 �Execute� keyword facilitates calling the VB script file�s CATMain method by passing it the AMPPath object as the single
 argument. 

 **USAGE :**

	      This interface can be used only during AMP primitive file execution and
       not in a stand alone VB script file. This interface can only be used in 
       conjunction with AMPPath interface. Please see the usage instructions
       in the AMPPath interface.---

 ## Method Index
 
    [**AddAttributeReal**](#AddAttributeReal)
  Function to add real attribute on the given AMPTag.
 
    [**AddAttributeString**](#AddAttributeString)
  Function to add string attribute on the given AMPTag.
 
    [**AddAuxAttribute**](#AddAuxAttribute)
  Function to add an auxilliary attribute to the given AMPTag.
 
    [**GetAttributeValueReal**](#GetAttributeValueReal)
  Function to get the value of the given real attribute on the given AMPTag.
 
    [**GetAttributeValueString**](#GetAttributeValueString)
  Function to get the value of the given string attribute on the given AMPTag.
 
    [**GetAuxAttribute**](#GetAuxAttribute)
  Function to get an auxilliary attribute value of the given AMPTag.
 
    [**GetAuxAttributeNum**](#GetAuxAttributeNum)
  Function to get the number of auxilliary attributes of the given AMPTag.
 
    [**GetAuxAxesValues**](#GetAuxAxesValues)
  Function to get the auxilliary axes values of the given AMPTag.
 
    [**GetConfig**](#GetConfig)
  Function to get the config value of the given AMPTag.
 
    [**GetOpType**](#GetOpType)
  Function to get the operation type of the given AMPTag.
 
    [**GetPosition**](#GetPosition)
  Function to get the position( array of doubles; X, Y, Z, Yaw, Roll, Pitch values ) of the given AMPTag.
 
    [**GetType**](#GetType)
  Function to get the type of the given AMPTag.
 
    [**GetVia**](#GetVia)
  Function to get the via status of the given AMPTag.
 
    [**GetWeldSpeed**](#GetWeldSpeed)
  Function to get the weld speed of the given AMPTag.
 
    [**RemoveAttribute**](#RemoveAttribute)
  Function to remove an existing attribute on the given AMPTag.
 
    [**RemoveAuxAttribute**](#RemoveAuxAttribute)
  Function to remove an auxilliary attribute of the given AMPTag.
 
    [**SetAttributeValueReal**](#SetAttributeValueReal)
  Function to set the value of the given real attribute on the given AMPTag.
 
    [**SetAttributeValueString**](#SetAttributeValueString)
  Function to set the value of the given string attribute on the given AMPTag.
 
    [**SetAuxAxesValues**](#SetAuxAxesValues)
  Function to set the auxilliary axes values of the given AMPTag.
 
    [**SetConfig**](#SetConfig)
  Function to set the config value of the given AMPTag.
 
    [**SetOpType**](#SetOpType)
  Function to set the operation type of the given AMPTag.
 
    [**SetPosition**](#SetPosition)
  Function to set the position( array of doubles; X, Y, Z, Yaw, Roll, Pitch values ) of the given AMPTag.
 
    [**SetType**](#SetType)
  Function to set the type of the given AMPTag.
 
    [**SetVia**](#SetVia)
  Function to set the via status of the given AMPTag.
 
    [**SetWeldSpeed**](#SetWeldSpeed)
  Function to set the weld speed of the given AMPTag.

 ## Methods   

   **Parameters:**

     Name
        Name of the attribute to be added.
 
     Value
        Value of the added attribute.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     Name
        Name of the attribute to be added.
 
     Value
        Value of the added attribute.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iName
        The name of the auxilliary attribute.
 
     iValue
        The value of the auxilliary attribute.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     Name
        Name of the attribute whose value has to be obtained.
 
     Value
        Value of the attribute.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     Name
        Name of the attribute whose value has to be obtained.
 
     Value
        Value of the attribute.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIndex
        The index of the auxilliary attribute.
 
     oName
        The name of the auxilliary attribute.
 
     oValue
        The value of the auxilliary attribute.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oNum
        The number of auxilliary attributes of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oAuxillaryAxisValues
        The auxilliary axes values of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oconfig
        The config value of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oOpType
        The operation type of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oTransform
        Array containing X, Y, Z, Yaw, Roll, Pitch values in sequence.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oTagType
        The type of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oViaStatus
        The via status of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oSpeed
        The weld speed of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     Name
        Name of the attribute to be removed.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIndex
        The index of the auxilliary attribute.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     Name
        Name of the attribute whose value has to be set.
 
     Value
        The Value to be set.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     Name
        Name of the attribute whose value has to be set.
 
     Value
        The Value to be set.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iAuxillaryAxisValues
        The auxilliary axes values of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iconfig
        The config value of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iOpType
        The operation type to be set for the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iTransform
        Array containing X, Y, Z, Yaw, Roll, Pitch values in sequence.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iTagType
        The type to be set for the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iViaStatus
        The via status of the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iSpeed
        The weld speed to be set for the given AMPTag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

---
