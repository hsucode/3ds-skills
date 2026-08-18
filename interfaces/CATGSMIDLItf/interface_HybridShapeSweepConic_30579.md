# HybridShapeSweepConic (Object)

*** Represents the hybrid shape conic sweep  feature.***  

 **Role**: To access the data of the conic sweep feature .
 Use the  to create a HybridShapeConicSweep object.
---

 ## Property Index
 
    [**CanonicalDetection**](#CanonicalDetection)
  Returns or sets whether canonical surfaces of the swept surface are detected.
 
    [**FifthGuideCrv**](#FifthGuideCrv)
  Returns or sets the fifth guide curve.
 
    [**FirstGuideCrv**](#FirstGuideCrv)
  Returns or sets the first guide curve.
 
    [**FourthGuideCrv**](#FourthGuideCrv)
  Returns or sets the fourth guide curve.
 
    [**GuideDeviation**](#GuideDeviation)
  Returns deviation value (length) from guide curves allowed during sweeping operation in order to smooth it.
 
    [**GuideDeviationActivity**](#GuideDeviationActivity)
  Returns or sets information whether a deviation from guide curves is allowed or not.
 
    [**Parameter**](#Parameter)
  Returns or sets the parameter for conic sweep operation.
 
    [**ParameterLaw**](#ParameterLaw)
  Returns or sets the parameter law useful in conic sweep operation.
 
    [**ParameterLawInversion**](#ParameterLawInversion)
  Returns or sets the parameter law inversion flag of conic sweep operation.
 
    [**ParameterLawType**](#ParameterLawType)
  Returns or sets the parameter law type in conic sweep operation.
 
    [**SecondGuideCrv**](#SecondGuideCrv)
  Returns or sets the second guide curve.
 
    [**SmoothActivity**](#SmoothActivity)
  Returns  or sets information whether sweeping operation is smoothed or not.
 
    [**SmoothAngleThreshold**](#SmoothAngleThreshold)
  Returns  angular threshold under which discontinuities .
 
    [**Spine**](#Spine)
  Returns or sets the spine (optional) for sweep operation.
 
    [**ThirdGuideCrv**](#ThirdGuideCrv)
  Returns or sets the third guide curve.

 ## Method Index
 
    [**GetLongitudinalRelimiters**](#GetLongitudinalRelimiters)

    [**GetNbGuides**](#GetNbGuides)
  Gets the number of guides.
 
    [**GetParameterLaw**](#GetParameterLaw)
   Gets the parameter law used in conic sweep operation.
 
    [**GetRelimiters**](#GetRelimiters)
  Retrieves the elements relimiting the spine (or the default spine).
 
    [**GetTangency**](#GetTangency)
  Gets  tangency surface or curve and its angle given the guide curve index.
 
    [**GetTangencyAngleLawInversion**](#GetTangencyAngleLawInversion)
  Gets information whether tangency angle law has to be inverted or not
			for a specified guide curve.
 
    [**GetTangencyLaw**](#GetTangencyLaw)
  Gets tangency surface or curve and its angle given the guide curve index.
 
    [**RemoveGuide**](#RemoveGuide)
  Removes a guide curve given its index.
 
    [**RemoveParameter**](#RemoveParameter)
  Removes conical sweep parameter, whether it is a single value or a law.
 
    [**RemoveTangency**](#RemoveTangency)
  removes tangency surface or curve and its angle given the guide curve index.
 
    [**SetGuideDeviation**](#SetGuideDeviation)
  Sets deviation value (length) from guide curves allowed during sweeping
 operation in order to smooth it.
 
    [**SetLongitudinalRelimiters**](#SetLongitudinalRelimiters)

    [**SetParameterLaw**](#SetParameterLaw)
  Sets the parameter law that will be used in conic sweep operation.
 
    [**SetRelimiters**](#SetRelimiters)
 	 Sets the elements relimiting the spine (or the default spine).
 
    [**SetSmoothAngleThreshold**](#SetSmoothAngleThreshold)
  Sets angular threshold under which discontinuities.
 
    [**SetTangency**](#SetTangency)
   Sets tangency surface or curve and its angle given the guide curve index.
 
    [**SetTangencyAngleLawInversion**](#SetTangencyAngleLawInversion)
  Sets information whether tangency angle law has to be inverted or not
			for a specified guide curve.
 
    [**SetTangencyLaw**](#SetTangencyLaw)
  Sets tangency surface or curve and its angle given the guide curve index.

 ## Properties   

   **See also:** 

 ## Methods   

   **Deprecated:** 
    V5R16 CATHybridShapeSweepConic#GetRelimiters
 Gets the elements relimiting the spine (or the default spine).
   
 param :  opIAElem1 
   First relimiting feature (plane or point)
   
 param :  opIAElem2
   Second relimiting feature (plane or point)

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

   **Deprecated:** 
    V5R16 CATHybridShapeSweepConic#SetRelimiters
  Sets the elements relimiting the spine (or the default spine).
   
 param :  ipIAElem1 
   First relimiting feature (plane or point)
   
 param :  ipIAElem2
   Second relimiting feature (plane or point)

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
