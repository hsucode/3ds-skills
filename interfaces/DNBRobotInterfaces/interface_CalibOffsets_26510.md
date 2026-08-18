# CalibOffsets (Object)

*** Interface to set Robot base/Tool offsets based on Calibration.***  

 **Role**: 
  This interface provides methods to get/set calibration offsets related to Robot base and Robot tool position.---

 ## Method Index
 
    [**ApplyCorrectedBaseOffset**](#ApplyCorrectedBaseOffset)
   Applies corrected base offset.
 
    [**ApplyCorrectedToolOffset**](#ApplyCorrectedToolOffset)
  Applies corrected tool offset.
 
    [**ApplyNominalBaseOffset**](#ApplyNominalBaseOffset)
   Applies the nominal base offset.
 
    [**ApplyNominalToolOffset**](#ApplyNominalToolOffset)
  Applies nominal tool offset.
 
    [**GetCalibReferenceFile**](#GetCalibReferenceFile)
   Retrieve the reference calibration file.
 
    [**GetCorrectedBaseOffset**](#GetCorrectedBaseOffset)
    Retrieve corrected base offset for the robot base wrt robot base reference position.
 
    [**GetCorrectedToolOffset**](#GetCorrectedToolOffset)
    Retrieve corrected tool offset for the robot wrt robot mount position.
 
    [**GetNominalBaseOffset**](#GetNominalBaseOffset)
    Retrieve nominal base offset for the robot base wrt robot base reference position.
 
    [**GetNominalToolOffset**](#GetNominalToolOffset)
    Retrieve nominal tool offset for the robot wrt robot mount position.
 
    [**GetReferenceBasePosition**](#GetReferenceBasePosition)
    Retrieve current reference base position of robot.
 
    [**SetCalibReferenceFile**](#SetCalibReferenceFile)
   Set the reference calibration file.
 
    [**SetCorrectedBaseOffset**](#SetCorrectedBaseOffset)
    Set corrected base offset for the robot base wrt robot base reference position.
 
    [**SetCorrectedToolOffset**](#SetCorrectedToolOffset)
    Set corrected tool offset for the robot wrt robot mount position.
 
    [**SetNominalBaseOffset**](#SetNominalBaseOffset)
    Set nominal base offset for the robot base wrt robot base reference position.
 
    [**SetNominalToolOffset**](#SetNominalToolOffset)
    Set nominal tool offset for the robot wrt robot mount position.
 
    [**SetReferenceBasePosition**](#SetReferenceBasePosition)
    Set reference base position of robot.

 ## Methods   

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     iCalibReferenceFile
        Full path of reference calibration file.

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Corrected robot base offset(in m).
   
     y
        Y coordinate of the Corrected robot base offset(in m).
   
     z
        Z coordinate of the Corrected robot base offset(in m).
   
     roll
        Roll angle of the Corrected robot base offset(in deg).
   
     pitch
        Pitch angle of the Corrected robot base offset(in deg).
   
     yaw
        Pitch angle of the Corrected robot base offset(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Corrected tool offset(in m).
   
     y
        Y coordinate of the Corrected tool offset(in m).
   
     z
        Z coordinate of the Corrected tool offset(in m).
   
     roll
        Roll angle of the Corrected tool offset(in deg).
   
     pitch
        Pitch angle of the Corrected tool offset(in deg).
   
     yaw
        Pitch angle of the Corrected tool offset(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Nominal robot base offset(in m).
   
     y
        Y coordinate of the Nominal robot base offset(in m).
   
     z
        Z coordinate of the Nominal robot base offset(in m).
   
     roll
        Roll angle of the Nominal robot base offset(in deg).
   
     pitch
        Pitch angle of the Nominal robot base offset(in deg).
   
     yaw
        Pitch angle of the Nominal robot base offset(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Nominal tool offset(in m).
   
     y
        Y coordinate of the Nominal tool offset(in m).
   
     z
        Z coordinate of the Nominal tool offset(in m).
   
     roll
        Roll angle of the Nominal tool offset(in deg).
   
     pitch
        Pitch angle of the Nominal tool offset(in deg).
   
     yaw
        Pitch angle of the Nominal tool offset(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the reference base position(in m).
   
     y
        Y coordinate of the reference base position(in m).
   
     z
         Z coordinate of the reference base position(in m).
   
     roll
        Roll angle of the reference base position(in deg).
   
     pitch
        Pitch angle of the reference base position(in deg).
   
     yaw
        Yaw angle of the reference base position(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     iCalibReferenceFile
        Full path of reference calibration file.

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Corrected robot base offset(in m).
   
     y
        Y coordinate of the Corrected robot base offset(in m).
   
     z
        Z coordinate of the Corrected robot base offset(in m).
   
     roll
        Roll angle of the Corrected robot base offset(in deg).
   
     pitch
        Pitch angle of the Corrected robot base offset(in deg).
   
     yaw
        Pitch angle of the Corrected robot base offset(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Corrected tool offset(in m).
   
     y
        Y coordinate of the Corrected tool offset(in m).
   
     z
        Z coordinate of the Corrected tool offset(in m).
   
     roll
        Roll angle of the Corrected tool offset(in deg).
   
     pitch
        Pitch angle of the Corrected tool offset(in deg).
   
     yaw
        Pitch angle of the Corrected tool offset(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Nominal robot base offset(in m).
   
     y
        Y coordinate of the Nominal robot base offset(in m).
   
     z
        Z coordinate of the Nominal robot base offset(in m).
   
     roll
        Roll angle of the Nominal robot base offset(in deg).
   
     pitch
        Pitch angle of the Nominal robot base offset(in deg).
   
     yaw
        Pitch angle of the Nominal robot base offset(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Nominal tool offset(in m).
   
     y
        Y coordinate of the Nominal tool offset(in m).
   
     z
        Z coordinate of the Nominal tool offset(in m).
   
     roll
        Roll angle of the Nominal tool offset(in deg).
   
     pitch
        Pitch angle of the Nominal tool offset(in deg).
   
     yaw
        Pitch angle of the Nominal tool offset(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x
        X coordinate of the Robot base position(in m).
   
     y
        Y coordinate of the Robot base position(in m).
   
     z
        Z coordinate of the Robot base position(in m).
   
     roll
        Roll angle of the Robot Base position(in deg).
   
     pitch
        Pitch angle of the Robot Base position(in deg).
   
     yaw
        Pitch angle of the Robot Base position(in deg).

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

---
