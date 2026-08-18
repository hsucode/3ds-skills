# HybridShapeRevol (Object)

*** The Revol feature : an Revol is made up of a face to process  and one Revol parameter.***  

 **Role**: To access the data of the hybrid shape revol feature object. 
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 
   
---

 ## Property Index
 
    [**Axis**](#Axis)
  **Role**: To get_Axis on the object.
 
    [**BeginAngle**](#BeginAngle)
  **Role**: To get_BeginAngle on the object.
 
    [**Context**](#Context)
  Returns or sets the context on Revolve feature.
 
    [**EndAngle**](#EndAngle)
  **Role**: To get_EndAngle on the object.
 
    [**FirstLimitType**](#FirstLimitType)
  Returns or sets the First limit type.
 
    [**FirstUptoElement**](#FirstUptoElement)
  Returns or sets the First up-to element used to limit Revolution.
 
    [**Orientation**](#Orientation)
  Gets or sets  orientation of the revolution.
 
    [**Profil**](#Profil)
  **Role**: To get_Profil on the object.
 
    [**SecondLimitType**](#SecondLimitType)
  Returns or sets the Second limit type.
 
    [**SecondUptoElement**](#SecondUptoElement)
  Returns or sets the Second up-to element used to limit Revolution.

 ## Properties   

 **Role**: To get_Axis on the object. 

   **Parameters:**

     oDir
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Role**: To get_BeginAngle on the object. 

   **Parameters:**

     oAngle
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Example**:
 
 This example retrieves in `oContext` the context
 for the `Revol` hybrid shape feature.


 **Role**: To get_EndAngle on the object. 

   **Parameters:**

     oAngle
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Example**:
 
 This example retrieves in `oLim1Type` the first limit type
 for the `Revolve` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Lim1Elem` the First up-to element
 for the `Revolve` hybrid shape feature.


 **Role**: To get_Profil on the object. 

   **Parameters:**

     oProfil
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Example**:
 
 This example retrieves in `oLim2Type` the second limit type
 for the `Revolve` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Lim2Elem` the Second up-to element
 for the `Revolve` hybrid shape feature.


---
