# RobControllerFactory (Object)

*** Interface to manipulate Robot Controller.***  

 **Role:**
 This interface provides methods to operate attributes related to
 robot controller, especially profiles.---

 ## Method Index
 
    [**CreateGenericAccuracyProfile**](#CreateGenericAccuracyProfile)
  Creates a Generic Accuracy Profile.
 
    [**CreateGenericMotionProfile**](#CreateGenericMotionProfile)
  Creates a Generic Motion Profile.
 
    [**CreateGenericObjFrameProfile**](#CreateGenericObjFrameProfile)
  Creates a Generic Object-Frame Profile.
 
    [**CreateGenericToolProfile**](#CreateGenericToolProfile)
  Creates a Generic Tool Profile.

 ## Methods   

   **Parameters:**

     oAccuracyProfile
        Created Accuracy Profile.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oMotionProfile
        Created Motion Profile.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oObjFrameProfile
        Created ObjFrame Profile.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

   **Parameters:**

     oToolProfile
        Created Tool Profile.

   **Returns:** 
    an HRESULT value.
 **Legal values**:
 
 - S_OK if the operation succeeds 
 - E_FAIL otherwise .

---
