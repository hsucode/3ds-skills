# HybridShapeExtrude (Object)

*** The Extrude feature : an Extrude is made up of a face to process and one Extrude parameter.***  

 **Role**: To access the data of the hybrid shape extrude feature object.
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 
   
---

 ## Property Index
 
    [**BeginOffset**](#BeginOffset)
  **Role**: To get_BeginOffset on the object.
 
    [**Context**](#Context)
  Returns or sets the context on Extrude feature.
 
    [**Direction**](#Direction)
  **Role**: To get_Direction on the object.
 
    [**EndOffset**](#EndOffset)
  **Role**: To get_EndOffset on the object.
 
    [**ExtrudedObject**](#ExtrudedObject)
  **Role**: To get_ExtrudedObject on the object.
 
    [**FirstLimitType**](#FirstLimitType)
  Returns or sets the First limit type.
 
    [**FirstUptoElement**](#FirstUptoElement)
  Returns or sets the First up-to element used to limit extrusion.
 
    [**Orientation**](#Orientation)
  Gets or sets  orientation of the extrude.
 
    [**SecondLimitType**](#SecondLimitType)
  Returns or sets the Second limit type.
 
    [**SecondUptoElement**](#SecondUptoElement)
  Returns or sets the Second up-to element used to limit extrusion.
 
    [**SymmetricalExtension**](#SymmetricalExtension)
  Returns or Sets the Symmetrical Extension of Extrude (Limit 2 = -Limit 1).

 ## Properties   

 **Role**: To get_BeginOffset on the object. For surface extrude, if limit type is upto, this offset value is not used.
 In case of Volume Extrude, if the up-to element is specified, this will act as offset value from the upto element.

   **Parameters:**

     oExtrude
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Example**:
 
 This example retrieves in `oContext` the context
 for the `Extrude1` hybrid shape feature.


 **Role**: To get_Direction on the object. 

   **Parameters:**

     oDir
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Role**: To get_EndOffset on the object. For surface extrude, if limit type is upto, this offset value is not used.
 In case of Volume Extrude, if the up-to element is specified, this will act as offset value from the upto element.

   **Parameters:**

     oExtrude
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Role**: To get_ExtrudedObject on the object. 

   **Parameters:**

     oFaceToExtrude
       return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Example**:
 
 This example retrieves in `oLim1Type` the first limit type
 for the `Extrude` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Lim1Elem` the First up-to element
 for the `Extrude` hybrid shape feature.


 **Example**:
 
 This example retrieves in `oLim2Type` the second limit type
 for the `Extrude` hybrid shape feature.


 **Example**:
 
 This example retrieves in `Lim2Elem` the Second up-to element
 for the `Extrude` hybrid shape feature.


   **Parameters:**

     iSym
          Symetry flag

---
