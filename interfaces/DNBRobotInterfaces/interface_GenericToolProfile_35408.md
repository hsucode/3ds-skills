# GenericToolProfile (Object)

*** Interface to manage Generic Tool Profile of Robot controller.***  

 **Role**: 
  This interface provides methods to get/set data  related to Tool
  Profile.---

 ## Method Index
 
    [**GetCentroid**](#GetCentroid)
   Retrieve the underlying x,y,z of the Tool centroid.
 
    [**GetController**](#GetController)
  Retrieves controller owning the profile.
 
    [**GetInertia**](#GetInertia)
  Get the underlying coefficient of the tool inertia.
 
    [**GetMass**](#GetMass)
   Retrieves the mass of the tool.
 
    [**GetName**](#GetName)
    Gets name of the Tool Profile.
 
    [**GetTCPOffset**](#GetTCPOffset)
   Retrieve the underlying x,y,z, roll, pitch, yaw of the Tool TCP offset.
 
    [**GetToolMobility**](#GetToolMobility)
   Retrieves tool mobility.
 
    [**SetCentroid**](#SetCentroid)
   Set the tool centroid of Profile.
 
    [**SetInertia**](#SetInertia)
  Set the underlying coefficient of the tool inertia.
 
    [**SetMass**](#SetMass)
   Set tool mass.
 
    [**SetName**](#SetName)
    Set name of the Tool Profile.
 
    [**SetTCPOffset**](#SetTCPOffset)
   Set the underlying x,y,z, roll, pitch, yaw of the tool TCP offset.
 
    [**SetToolMobility**](#SetToolMobility)
   Set tool mobility.

 ## Methods   

   **Parameters:**

     cx,
      The out parameter contains X Coordinate of the Tool centroid.
  
     cy,
      The out parameter contains Y Coordinate of the Tool centroid.
  
     cz,
      The out parameter contains Z Coordinate of the Tool centroid.

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     oController
      This parameter contains pointer to controller.

   **Returns:** 
      An HRESULT.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     Ixx,
      The Ixx coefficient.
  
     Iyy,
      The Ixx coefficient.
  
     Izz,
      The Ixx coefficient.
  
     Ixy,
      The Ixx coefficient.
  
     Iyz,
      The Ixx coefficient.
  
     Izx,
      The Ixx coefficient.

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     mass
      This out parameter contains mass of the tool.

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     oName
        Name of the required Tool Profile.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x,
      The out parameter contains X Coordinate.
  
     y,
      The out parameter contains Y Coordinate.
  
     z,
      The out parameter contains Z Coordinate.
  
     roll,
      The out parameter contains roll Coordinate.
  
     pitch,
      The out parameter contains pitch Coordinate.
  
     yaw,
      The out parameter contains yaw Coordinate.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     oMobile
      This out parameter contains whether tool is mobiled.

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     cx,
      The X Coordinate of tool centroid.
  
     cy,
      The Y Coordinate of tool centroid.
  
     cz,
      The Z Coordinate of tool centroid.

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     Ixx,
      The Ixx coefficient.
  
     Iyy,
      The Ixx coefficient.
  
     Izz,
      The Ixx coefficient.
  
     Ixy,
      The Ixx coefficient.
  
     Iyz,
      The Ixx coefficient.
  
     Izx,
      The Ixx coefficient.

   **Returns:** 
      an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

   **Parameters:**

     mass
      set mass of tool .

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     iName
        Name of the Tool Profile to be set.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     x,
      The X Coordinate.
  
     y,
      The Y Coordinate.
  
     z,
      The Z Coordinate.
  
     roll,
      The roll Coordinate.
  
     pitch,
      The pitch Coordinate.
  
     yaw,
      The yaw Coordinate.

   **Returns:** 
      an HRESULT value.
   **Legal values**:
   
   - S_OK if the operation succeeds 
   - E_FAIL otherwise .

   **Parameters:**

     iMobile
      set whether tool is mobile or not.

   **Returns:** 
     an HRESULT value.
  **Legal values**:
  
  - S_OK if the operation succeeds 
  - E_FAIL otherwise .

---
