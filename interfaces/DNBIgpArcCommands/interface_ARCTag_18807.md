# ARCTag (Object)

*** Interface representing a Tag.***  

 **Role**: This interface is used to work with ARCTag.

The following code snippet can be used to obtain a Tag from a selected Product 

""---

 ## Method Index
 
    [**GetARCTagGroup**](#GetARCTagGroup)
  Function to get the parent ARC TagGroup of the ARC tag.
 
    [**GetAuxAxesValues**](#GetAuxAxesValues)
  Function to get the aux axes values associated with the ARC tag.
 
    [**GetBaseSurfaceNormal**](#GetBaseSurfaceNormal)
  Function to get the Base Surface Normal associated with the ARC tag.
 
    [**GetIndex**](#GetIndex)
  Function to get the index of the ARC tag in it's parent ARC TagGroup.
 
    [**GetTag**](#GetTag)
  Function to get the underlying basic Tag.
 
    [**GetTagParam**](#GetTagParam)
  Function to get the value of a given ARC tag parameter.
 
    [**GetWallSurfaceNormal**](#GetWallSurfaceNormal)
  Function to get the Wall Surface Normal associated with the ARC tag.
 
    [**GetWeldGeometry**](#GetWeldGeometry)
  Function to find whether wall/base normals are available for the ARC tag.
 
    [**Rotate**](#Rotate)
  Function to Rotate the ARC tag about a given direction vector as the axis of rotation.
 
    [**RotateX**](#RotateX)
  Function to rotate the ARC tag about it's x-axis.
 
    [**RotateY**](#RotateY)
  Function to rotate the ARC tag about it's y-axis.
 
    [**RotateZ**](#RotateZ)
  Function to rotate the ARC tag about it's z-axis.
 
    [**SetBaseSurfaceNormal**](#SetBaseSurfaceNormal)
  Function to set the Base Surface Normal associated with the ARC tag.
 
    [**SetTagParam**](#SetTagParam)
  Function to set the value of a given ARC tag parameter.
 
    [**SetWallSurfaceNormal**](#SetWallSurfaceNormal)
  Function to set the Wall Surface Normal associated with the ARC tag.
 
    [**SetWeldGeometry**](#SetWeldGeometry)
  Function to set the flag for the availability of wall/base normals for the ARC tag.
 
    [**Translate**](#Translate)
  Function to translate the ARC tag along a given direction vector.
 
    [**TranslateAlongSeam**](#TranslateAlongSeam)
  Function to translate the ARC tag along the seam.

 ## Methods   

   **Parameters:**

     oARCTagGroup
        the parent ARCTagGroup.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     ioAuxAxesValuesList
        the aux axes values( array of double values ) associated with the ARC tag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oWallVec
        Base surface normal vector( array of 3 real values ).

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oIndex
        the index of the ARC tag in it's parent ARC TagGroup.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oTag
        the underlying basic Tag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iParamName
        the name of the ARC tag parameter.
     Values of following ARC tag parameters can be gotten:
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

     oWallVec
        Wall surface normal vector( array of 3 real values ).

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     bStatus
        Boolean flag indicating whether wall/base normals are set for the ARC tag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iAngle
        the angle by which the ARC tag should be rotated about the given direction vector as the axis of rotation.
 
     iDirVector
        the given direction vector( array of 3 real values; axis of rotation ) about which the ARC tag has to be rotated.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iAngle
        the angle by which the ARC tag should be rotated about it's x-axis.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iAngle
        the angle by which the ARC tag should be rotated about it's y-axis.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iAngle
        the angle by which the ARC tag should be rotated about it's z-axis.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iBaseVec
        Base surface normal vector( array of 3 real values ).

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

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

     iWallVec
        Wall surface normal vector( array of 3 real values ).

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     bStatus
        Boolean flag indicating whether wall/base normals should be available for the ARC tag.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iDistance
        the distance by which the ARC tag should be translated along the given direction vector.
 
     iDirVector
        the given direction vector( array of 3 real values ) along which the ARC tag has to be translated.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     iDistance
        the distance by which the ARC tag should be translated along the seam.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

---
