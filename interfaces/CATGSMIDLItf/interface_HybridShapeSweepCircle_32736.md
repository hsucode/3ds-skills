# HybridShapeSweepCircle (Object)

*** Represents the hybrid shape sweep circle feature object.***  

 **Role**: To access the data of the hybrid shape sweep circle feature object.
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 

   **See also:** 

---

 ## Property Index
 
    [**CanonicalDetection**](#CanonicalDetection)
  Returns or sets whether canonical surfaces of the swept surface are detected.
 
    [**ChoiceNo**](#ChoiceNo)
  Returns or sets the choice number, which corresponds to each solution
 of a given circular sweep case.
 
    [**Context**](#Context)
  Returns or sets the context on Sweep feature.
 
    [**FirstAngleLaw**](#FirstAngleLaw)
  Returns or sets the first angle law useful in some circular sweep types.
 
    [**FirstAngleLawInversion**](#FirstAngleLawInversion)
  Returns or sets the first angle law inversion information.
 
    [**FirstGuideCrv**](#FirstGuideCrv)
  Returns or sets the sweep operation first guide curve.
 
    [**GuideDeviation**](#GuideDeviation)
  Returns the deviation value (length) from guide curves allowed during a sweeping operation in order to smooth it.
 
    [**GuideDeviationActivity**](#GuideDeviationActivity)
  Returns or sets information whether a deviation from guide curves is allowed or not.
 
    [**Mode**](#Mode)
  Returns or sets the circular sweep mode.
 
    [**RadiusLaw**](#RadiusLaw)
  Returns or sets the radius law feature.
 
    [**RadiusLawInversion**](#RadiusLawInversion)
  Returns or sets the radius law inversion information.
 
    [**RadiusLawType**](#RadiusLawType)
  Returns or sets the radius law type.
 
    [**Reference**](#Reference)
  Returns or sets the reference (functional curve or guide surface).
 
    [**SecondAngleLaw**](#SecondAngleLaw)
  Returns or sets the second angle law useful in some circular sweep types.
 
    [**SecondAngleLawInversion**](#SecondAngleLawInversion)
  Returns or sets the second angle law inversion information.
 
    [**SecondGuideCrv**](#SecondGuideCrv)
  Returns or sets the sweep operation second guide curve.
 
    [**SmoothActivity**](#SmoothActivity)
  Returns or sets information whether a sweeping operation is smoothed or not.
 
    [**SmoothAngleThreshold**](#SmoothAngleThreshold)
  Returns the angular threshold.
 
    [**Spine**](#Spine)
  Returns or sets the sweep operation spine (optional).
 
    [**ThirdGuideCrv**](#ThirdGuideCrv)
  Returns or sets the sweep operation third guide curve.
 
    [**TrimOption**](#TrimOption)
  Returns or sets the trim option status.

 ## Method Index
 
    [**GetAngle**](#GetAngle)
  Returns the angle values useful in some circular sweep types.
 
    [**GetAngleLawTypes**](#GetAngleLawTypes)
  Retrieves angle law types.
 
    [**GetFirstAngleLaw**](#GetFirstAngleLaw)
  Retrieves the first angle law useful in some circular sweep types.
 
    [**GetLongitudinalRelimiters**](#GetLongitudinalRelimiters)

    [**GetNbAngle**](#GetNbAngle)
  Retrieves the number of angles.
 
    [**GetNbGuide**](#GetNbGuide)
  Retrieves the number of guide curves.
 
    [**GetNbRadius**](#GetNbRadius)
  Retrieves the number of radii.
 
    [**GetRadius**](#GetRadius)
  Returns the radius value useful in some circular sweep types.
 
    [**GetRelimiters**](#GetRelimiters)
  Retrieves the elements relimiting the spine (or the default spine).
 
    [**GetSecondAngleLaw**](#GetSecondAngleLaw)
  Retrieves the second angle law useful in some circular sweep types.
 
    [**GetTangencyChoiceNo**](#GetTangencyChoiceNo)
  Retrieves a sequence which identifies a solution among all possibilities
 of a circular profile sweep tangent to a surface.
 
    [**RemoveAngle**](#RemoveAngle)
  Removes an angle.
 
    [**RemoveGuide**](#RemoveGuide)
  Removes a guide curve.
 
    [**RemoveRadius**](#RemoveRadius)
  Removes a radius.
 
    [**SetAngle**](#SetAngle)
  Sets the angle values useful in some circular sweep types.
 
    [**SetAngleLawTypes**](#SetAngleLawTypes)
  Sets angle law types.
 
    [**SetFirstAngleLaw**](#SetFirstAngleLaw)
  Sets the first angle law useful in some circular sweep types.
 
    [**SetGuideDeviation**](#SetGuideDeviation)
  Sets the deviation value (length) from guide curves allowed during sweeping
 operation in order to smooth it.
 
    [**SetLongitudinalRelimiters**](#SetLongitudinalRelimiters)

    [**SetRadius**](#SetRadius)
  Sets the radius value useful in some circular sweep types.
 
    [**SetRelimiters**](#SetRelimiters)
 	 Sets the elements relimiting the spine (or the default spine).
 
    [**SetSecondAngleLaw**](#SetSecondAngleLaw)
  Sets the second angle law useful in some circular sweep types.
 
    [**SetSmoothAngleThreshold**](#SetSmoothAngleThreshold)
  Sets the angular threshold.
 
    [**SetTangencyChoiceNo**](#SetTangencyChoiceNo)
  Sets a sequence which identifies a solutionamong all possibilities
 of a circular profile sweep tangent to a surface.

 ## Properties   

 **Example**:
 
 This example retrieves in `oContext` the context
 for the `Sweep` hybrid shape feature.


 ## Methods   

   **Parameters:**

     iI
       The angle value index

   **Returns:** 
       The angle value

   **Parameters:**

     oFirstType
      The first type of law (from CATGSMBasicLawType enumeration).
   
   **Parameters:**

     oElem1
      The angle law start value
 
     oElem2
      The angle law end value
 
     olLawType
      The angle law type

   **Deprecated:** 
    V5R16 CATHybridShapeSweepCircle#GetRelimiters
 Retrieves the elements relimiting the spine (or the default spine).
 
   **Parameters:**

     opIAElem1
       The first relimiting feature (plane or point)
 
     opIAElem2
      The second relimiting feature (plane or point)

   **Parameters:**

     oAng
       The number of angles

   **Parameters:**

     oNum
       The number of guide curves

   **Parameters:**

     oRad
       The number of radii

   **Parameters:**

     iI
       The radius value index (1: start value, 2: end value)

   **Returns:** 
      The radius value

   **Parameters:**

     opIAElem1
       The first relimiting feature (plane or point)
 
     opOrient1
      Split direction for the first relimitation  

   0 means that the beginning of the spine (considering its orientation) is removed, 1 means that the end of the spine is removed
 
     opIAElem2
      The second relimiting feature (plane or point)
 
     opOrient2
      Split direction for the second relimitation

   **Parameters:**

     oElem1
      The angle law start value
 
     oElem2
      The angle law end value
 
     olLawType
      The angle law type

   **Parameters:**

     oNo
         Given the orientations, solution number in a distance ordered list.
   
     oShellOri
         This orientation allows to compute just the results that are tangent
      to a specific side of the shell. It can take three values:
      
   **Parameters:**

     iI
       The angle value index
 
     iElem
       The angle value

   **Parameters:**

     iFirstType
      The first type of law (from CATGSMBasicLawType enumeration).
   **Legal values**:
   
   **Parameters:**

     iElem1
      The angle law start value
 
     iElem2
      The angle law end value
 
     ilLawType
      The angle law type

   **Parameters:**

     iLength
       The deviation value

   **Deprecated:** 
    V5R16 CATHybridShapeSweepCircle#SetRelimiters
  Sets the elements relimiting the spine (or the default spine).
  
   **Parameters:**

     ipIAElem1
       The first relimiting feature (plane or point)
  
     ipIAElem2
      The second relimiting feature (plane or point)

   **Parameters:**

     iI
       The radius value index (1: start value, 2: end value)
 
     iRadius
      The radius value

   **Parameters:**

     ipIAElem1
    	  The first relimiting feature (plane or point)
  
     ipOrient1
      Split direction for the first relimitation  

   0 means that the beginning of the spine (considering its orientation) is removed, 1 means that the end of the spine is removed
  
     ipIAElem2
      The second relimiting feature (plane or point)
  
     ipOrient2
      Split direction for the second relimitation

   **Parameters:**

     iElem1
      The angle law start value
 
     iElem2
      The angle law end value
 
     ilLawType
      Tha angle law type

   **Parameters:**

     iAngle
       The angular threshold

   **Parameters:**

     iNo
         Given the orientations, solution number in a distance ordered list.
   
     iShellOri
         This orientation allows to compute just the results that are tangent
      to a specific side of the shell. It can take three values:
