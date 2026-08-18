# ARCTagGroup (Object)

*** Interface representing a Tag.***  

 **Role**: This interface is used to work with ARCTagGroup.

The following code snippet can be used to obtain a Tag from a selected Product 

""---

 ## Method Index
 
    [**ComputeDistanceAlongSeam**](#ComputeDistanceAlongSeam)
  Function to compute the distance along the seam between two ARC tags of the ARCTagGroup.
 
    [**GetARCTagsList**](#GetARCTagsList)
  Function to get all the ARC tags grouped by the ARCTagGroup.
 
    [**GetNumARCTags**](#GetNumARCTags)
  Function to get the total number of ARC tags grouped by the ARCTagGroup.
 
    [**GetTagGroup**](#GetTagGroup)
  Function to get the underlying basic TagGroup.
 
    [**GetTagParam**](#GetTagParam)
  Function to get the value of a given ARC tag parameter.
 
    [**RotateTag**](#RotateTag)
  Function to rotate the ARC tag with the given index about the given direction vector.
 
    [**RotateXTag**](#RotateXTag)
  Function to rotate the ARC tag with the given index about it's x-axis.
 
    [**RotateYTag**](#RotateYTag)
  Function to rotate the ARC tag with the given index about it's y-axis.
 
    [**RotateZTag**](#RotateZTag)
  Function to rotate the ARC tag with the given index about it's z-axis.
 
    [**SetTagParam**](#SetTagParam)
  Function to set the value of a given ARC tag parameter.
 
    [**TranslateTag**](#TranslateTag)
  Function to translate the ARC tag with the given index along the given direction vector.
 
    [**TranslateTagAlongSeam**](#TranslateTagAlongSeam)
  Function to translate the ARC tag with the given index along the seam.

 ## Methods   

   **Parameters:**

     iFirstTagIdx
        the index of the first tag.
 
     iSecondTagIdx
        the index of the second tag.
 
     oDistance
        the computed distance along the seam.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oARCTagList
        the ARC tags list.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oSize
        the total number of ARC tags grouped by the ARCTagGroup.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oTagGroup
        the underlying basic TagGroup.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIdx
        the index of the ARC tag in the ARCTagGroup.
 
     iParamName
        the name of the ARC tag parameter.
     Following ARC tag parameters can be set:
	 "WireAngle", "FlareAngle", "RakeAngle", "WireRollAngle", "BaseTangentOffset", 
     "WallTangentOffset", "ShiftDistance", "FlareLength", "StickOut", "TCPStickOut", "NearDistance"
 
     oVal
        the value of the ARC tag parameter.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIdx
        the index of the ARC tag in the ARCTagGroup.
 
     iAngle
        the angle by which the ARC tag should be rotated about the given direction vector.
 
     iDirVector
        the direction vector( array of 3 real values ).

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIdx
        the index of the ARC tag in the ARCTagGroup.
 
     iAngle
        the angle by which the ARC tag should be rotated about it's x-axis.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIdx
        the index of the ARC tag in the ARCTagGroup.
 
     iAngle
        the angle by which the ARC tag should be rotated about it's y-axis.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIdx
        the index of the ARC tag in the ARCTagGroup.
 
     iAngle
        the angle by which the ARC tag should be rotated about it's z-axis.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIdx
        the index of the ARC tag in the ARCTagGroup.
 
     iParamName
        the name of the ARC tag parameter.
     Following ARC tag parameters can be set:
	 "WireAngle", "FlareAngle", "RakeAngle", "WireRollAngle", "BaseTangentOffset", 
     "WallTangentOffset", "ShiftDistance", "FlareLength", "StickOut", "TCPStickOut", "NearDistance"
 
     iVal
        the value of the ARC tag parameter.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIdx
        the index of the ARC tag in the ARCTagGroup.
 
     iDistance
        the distance by which the ARC tag should be translated along the given direction vector.
 
     iDirVector
        the direction vector( array of 3 real values ).

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iIdx
        the index of the ARC tag in the ARCTagGroup.
 
     iDistance
        the distance by which the ARC tag should be translated along the seam.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

---
