# HybridShapeRollingOffset (Object)

*** The RollingOffset feature***  

---

 ## Property Index
 
    [**Offset**](#Offset)
  **Role**: To get_Offset on the object.
 
    [**Support**](#Support)
  **Role**: To manage the support on the object.

 ## Method Index
 
    [**getCurve**](#getCurve)
  **Role**: To get_Curve on the object.
 
    [**getNbCurve**](#getNbCurve)
  **Role**: To get_NbCurve on the object.
 
    [**getOffset**](#getOffset)
  **Role**: To getOffset on the object.
 
    [**putCurve**](#putCurve)
  **Role**: To add or remove a curve on the object.
 
    [**putOffset**](#putOffset)
  **Role**: To put_Offset on the object.

 ## Properties   

 **Role**: To get_Offset on the object. 

   **Parameters:**

     oOffset
       offset value 
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Role**: To manage the support on the object. 

   **Parameters:**

     iSupport
      return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 ## Methods   

 **Role**: To get_Curve on the object. 

   **Parameters:**

     iPos
       Position

   **See also:** 
   long
     oCurve
      return value for CATScript applications, with (IDLRETVAL) function type
   
   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Role**: To get_NbCurve on the object. 

   **Parameters:**

     CurvesNb
      Number of curves

   **See also:** 
   long
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Role**: To getOffset on the object. 

   **Parameters:**

     oOffset
       offset value 

   **See also:** 
   double
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Role**: To add or remove a curve on the object. 

   **Parameters:**

     iCurve
      Curve to Add/Remove if not present in the list, or to remove.

   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Role**: To put_Offset on the object. 

   **Parameters:**

     iOffset
       offset value

   **See also:** 
   double
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

---
