# HybridShapeIntegratedLaw (Object)

***   Represents the hybrid shape "integrated" law feature object.***  

 **Role**: To access the data of the hybrid shape "integrated" law feature object.
 Use the  CATIAHybridShapeFactory to create a HybridShapeIntegratedLaw  object.
 
   **See also:** 

---

 ## Property Index
 
    [**AdvancedLaw**](#AdvancedLaw)
  Gets or sets the external law.
 
    [**EndParam**](#EndParam)
  Gets end parameter.
 
    [**ImplicitLawInterpolationMode**](#ImplicitLawInterpolationMode)
  Gets or sets Interpolation mode for implicit law.
 
    [**InvertMappingLaw**](#InvertMappingLaw)
  Gets or sets the mapping orientation of the law.
 
    [**PitchLawType**](#PitchLawType)
  Gets or sets pitch law type.
 
    [**Spine**](#Spine)
  Gets or sets Spine for implicit law.
 
    [**StartParam**](#StartParam)
  Gets start parameter.

 ## Method Index
 
    [**AppendNewPointAndParam**](#AppendNewPointAndParam)
  Sets 'Point on spine' and associated parameter.
 
    [**GetPointAndParam**](#GetPointAndParam)
  Gets the point on spine and associated parameter at a given position.
 
    [**GetSize**](#GetSize)
  Gets the size of the list in the law i.
 
    [**RemoveAllPointsAndParams**](#RemoveAllPointsAndParams)
  Removes all the points and associated parameters.
 
    [**RemovePointAndParam**](#RemovePointAndParam)
  Removes a point and its parameter.
 
    [**SetEndParam**](#SetEndParam)
  Sets end parameter.
 
    [**SetStartParam**](#SetStartParam)
  Sets start parameter.

 ## Properties   

   **Parameters:**

     AdvancedLaw
         External Law
 This example retrieves in `ALaw` the external law
 for the `IntegratedLaw` hybrid shape feature.


   **Parameters:**

     EndParam
          Parameter
 This example retrieves in `EParam` the end parameter
 for the `IntegratedLaw` hybrid shape feature.


   **Parameters:**

     ImplicitLawInterpolationMode
           Implicit law interpolation mode
    ImplicitLawInterpolationMode = 0 : CATGSMImplicitLawInterpo_None
                                 = 1 : CATGSMImplicitLawInterpo_Linear
                                 = 2 : CATGSMImplicitLawInterpo_Cubic
 This example retrieves in `InterpolLawMode` the Interpolation mode
 for the `IntegratedLaw` hybrid shape feature.


   **Parameters:**

     InvertMappingLaw
          False : Law is applied from the beginning to the end of the curve (mapping is not inverted).
     
    True :  Law is applied from the end to the beginning of the curve (mapping is inverted).
 This example retrieves in `IMappingLaw` the mapping orientation of the law
 for the `IntegratedLaw` hybrid shape feature.


   **Parameters:**

     PitchLawType
         Type of law
    PitchLawType = 0 : None
	               = 1 : Constant
                 = 2 : Linear
                 = 3 : SType
                 = 4 : Advanced
                 = 5 : Implicit
 This example retrieves in `PLawType` the pitch law type
 for the `IntegratedLaw` hybrid shape feature.


   **Parameters:**

     Spine
           Spine on which implicit law inputs points are defined
 This example retrieves in `Spine1` the spine
 for the `IntegratedLaw` hybrid shape feature.


   **Parameters:**

     StartParam
          Parameter
 This example retrieves in `SParam` the start parameter
 for the `IntegratedLaw` hybrid shape feature.


 ## Methods   

   **Parameters:**

     iPoint
          Point on spine
   
     iParam
          Corresponding parameter

   **Parameters:**

     iPos
           given position
   
     oPoint
           point on spine
   
     oParam
           corresponding parameter

   **Parameters:**

     oSize
           size of the list.

   **Parameters:**

     iSpecPoint
           Point to remove

   **Parameters:**

     iEndParam
          Parameter

   **Parameters:**

     iStartParam
          Parameter

---
