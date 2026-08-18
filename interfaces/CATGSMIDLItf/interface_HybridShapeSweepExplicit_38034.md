# HybridShapeSweepExplicit (Object)

*** Represents the hybrid shape Sweep explicit feature object.***  

 **Role**: To access the data of the hybrid shape sweep explicit feature object.
   LICENSING INFORMATION: Creation of volume result requires GSO License
   
 if GSO License is not granted , settting of Volume context has not effect 

   **See also:** 

---

 ## Property Index
 
    [**AngleLaw**](#AngleLaw)
  Returns or sets the angle law feature associated to the reference surface.
 
    [**AngleLawInversion**](#AngleLawInversion)
  Returns or sets the angle law inversion information.
 
    [**AngleLawType**](#AngleLawType)
  Returns or sets the angle law type associated to the reference surface.
 
    [**CanonicalDetection**](#CanonicalDetection)
  Returns or sets whether canonical surfaces of the swept surface are detected.
 
    [**Context**](#Context)
  Returns or sets the context on Sweep feature.
 
    [**FirstGuideCrv**](#FirstGuideCrv)
  Gets  the first guide curve.
 
    [**GuideDeviation**](#GuideDeviation)
  Returns deviation value (length) from guide curves allowed during sweeping operation in order to smooth it.
 
    [**GuideDeviationActivity**](#GuideDeviationActivity)
  Returns or sets information whether a deviation from guide curves is allowed or not.
 
    [**GuideProjection**](#GuideProjection)
  Returns or sets the projection of the guide curve onto the reference plane in order
 to use it as spine, in pulling direction case only.
 
    [**Mode**](#Mode)
  Returns or sets positioning mode used for the profile.
 
    [**PositionMode**](#PositionMode)
  Returns or sets positioning mode.
 
    [**PositionedProfile**](#PositionedProfile)
  Returns or sets the positioning transformation associated to the
 explicit swept surface and which result corresponds to the 
 positioned profile.
 
    [**Profile**](#Profile)
  Gets  the profile to be swept out.
 
    [**ProfileXAxisComputationMode**](#ProfileXAxisComputationMode)
  Returns or sets the computation mode of the X axis (or direction) of the initial axis system
 (on the profile).
 
    [**PullingDirection**](#PullingDirection)
  Gets or sets the pulling direction
   
If the direction is specified, the plane normal to this direction is taken as reference surface.
 
    [**Reference**](#Reference)
   Returns or sets the reference surface (optional).
 
    [**SecondGuideCrv**](#SecondGuideCrv)
  Gets  the second guide curve (optional).
 
    [**SmoothActivity**](#SmoothActivity)
  Returns or sets information whether sweeping operation is smoothed or not.
 
    [**SmoothAngleThreshold**](#SmoothAngleThreshold)
  Returns angular threshold.
 
    [**SolutionNo**](#SolutionNo)
  Returns or sets the choice number, which corresponds to each solution
 of a given explicit sweep case.
 
    [**Spine**](#Spine)
  Returns or sets  the spine (optional) for sweep operation.
 
    [**SubType**](#SubType)
  Returns or sets the explicit sweep subtype.

 ## Method Index
 
    [**GetAngleRef**](#GetAngleRef)
  Gets the angle value associated to the reference surface.
 
    [**GetFittingPoints**](#GetFittingPoints)
  Gets the fitting points : located in the profile plane, these points are used
 for two-guide swept surfaces to determine guide intersection locations.
 
    [**GetLongitudinalRelimiters**](#GetLongitudinalRelimiters)

    [**GetNbAngle**](#GetNbAngle)
  Returns the number of Angles.
 
    [**GetNbGuide**](#GetNbGuide)
  Gets  the number of guides curves.
 
    [**GetNbPosAngle**](#GetNbPosAngle)
  Gets the number of numerical positioning parameters corresponding to
 angles from the default positions of the X axes.
 
    [**GetNbPosCoord**](#GetNbPosCoord)
  Gets the number of numerical positioning parameters corresponding to
 coordinates of the new axes systems origins.
 
    [**GetPosAngle**](#GetPosAngle)
  Gets angles if both profile and first sweep plane axis systems  from default positions.
 
    [**GetPosCoord**](#GetPosCoord)
  Gets translations coordinates if both profile axis system
  and first sweep plane axis system from default positions.
 
    [**GetPosDirection**](#GetPosDirection)
  Gets  the positioning directions : profile plane or first
  sweep plane X-axis direction.
 
    [**GetPosPoint**](#GetPosPoint)
  Gets  the points designated as the origins of the profile
  plane and first sweep plane.
 
    [**GetPosSwapAxes**](#GetPosSwapAxes)
  Gets axes inversion from previous definition for both profile
  plane and first sweep plane.
 
    [**GetRelimiters**](#GetRelimiters)
  Retrieves the elements relimiting the spine (or the default spine).
 
    [**IsSketchAxisUsedAsDefault**](#IsSketchAxisUsedAsDefault)
  Queries status wherere Sketch axis used as default or not.
 
    [**RemoveAngle**](#RemoveAngle)
  Removes an Angle.
 
    [**RemoveFittingPoints**](#RemoveFittingPoints)
  Removes the fitting points.
 
    [**RemoveGuide**](#RemoveGuide)
  Removes a guide curve.
 
    [**SetAngleRef**](#SetAngleRef)
  Sets the angle value associated to the reference surface.
 
    [**SetFittingPoints**](#SetFittingPoints)
  Sets the fitting points.
 
    [**SetGuideDeviation**](#SetGuideDeviation)
  Sets deviation value (length) from guide curves allowed during sweeping.
 
    [**SetLongitudinalRelimiters**](#SetLongitudinalRelimiters)

    [**SetPosAngle**](#SetPosAngle)
  Sets angles if both profile and first sweep plane axis systems
  from default positions.
 
    [**SetPosCoord**](#SetPosCoord)
  Sets translations coordinates if both profile axis system
  and first sweep plane axis system from default positions.
 
    [**SetPosDirection**](#SetPosDirection)
  Sets the positioning directions : profile plane or first
  sweep plane X-axis direction.
 
    [**SetPosPoint**](#SetPosPoint)
  Sets the points designated as the origins of the profile
  plane and first sweep plane.
 
    [**SetPosSwapAxes**](#SetPosSwapAxes)
  Sets  axes inversion from previous definition for both profile
  plane and first sweep plane.
 
    [**SetRelimiters**](#SetRelimiters)
 	 Sets the elements relimiting the spine (or the default spine).
 
    [**SetSmoothAngleThreshold**](#SetSmoothAngleThreshold)
  Sets angular threshold.
 
    [**UseSketchAxisAsDefault**](#UseSketchAxisAsDefault)
   Uses Sketch Axis As Default.

 ## Properties   

   **Parameters:**

     oElem
       Angle law element.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **See also:** 

   **Parameters:**

     oElem
      Angle law inversion information.

   **See also:** 

   **Parameters:**

     oElem
      Angle law type.

   **See also:** 

 **Example**:
 
 This example retrieves in `oContext` the context
 for the `Sweep` hybrid shape feature.


   **Parameters:**

     oElem
       Guide curve.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

   **Parameters:**

     oElem
     ** Values : **
   
   =  1 - CATGSMPositionMode_NoneOrPositioned : no positioning,  

   =  2 - CATGSMPositionMode_ExplicitSweep : the explicit profile is to
         be moved from its initial plane to the first sweep plane,  

   =  3 - CATGSMPositionMode_Develop : === DO NOT USE IN THIS CASE ===

   **See also:** 

 **Example**:
 
 This example retrieves in `oPosMode` the position mode
 for the `Sweep` hybrid shape feature.


   **Parameters:**

     oElem
       Positioning transformation / positioned profile.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **See also:** 

   **Parameters:**

     oElem
       Profile element.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

 **Example**:
 
 This example retrieves in `oDirCompMode` the Profile X Axis ComputationMode
 for the `Sweep` hybrid shape feature.


 **Example**:
 
 This example retrieves in `ohDir` the pulling direction feature  
 for the `Sweep` hybrid shape feature.


   **Parameters:**

     oElem
       Reference surface.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 

   **Parameters:**

     oElem
       Guide curve.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **Returns:** 
    HRESULT    S_OK   if Ok 
   E_FAIL else 
   return error code for C++ Implementations
 
   **See also:** 

   **Parameters:**

     oElem
       Spine curve.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **See also:** 

 ## Methods   

   **Parameters:**

     iI
       Angle value index (1: start value, 2: end value).
 
     oElem
       Angle value.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **See also:** 

   **Deprecated:** 
    V5R16 CATHybridShapeSweepExplicit#GetRelimiters
 Returns the elements relimiting the spine (or the default spine).
   
 param :  opIAElem1 
   First relimiting feature (plane or point)
   
 param :  opIAElem2
   Second relimiting feature (plane or point)

   **Parameters:**

     iI
       Index of numerical positioning coordinates in profile
           (value 1) or first sweep plane (value 2) axis system.
 
     oElem
       Angle value.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **See also:** 

   **Parameters:**

     iI
       Index of numerical positioning coordinates in profile
           (value 1 or 2) or first sweep plane (value 3 or 4) axis system.
 
     oElem
       Coordinate value.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **See also:** 

   **Parameters:**

     iI
       Plane index : 1 for profile plane, 2 for first sweep plane.
 
     oElem
       Direction element.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **See also:** 

   **Parameters:**

     iI
       Plane index : 1 for profile plane, 2 for first sweep plane.
 
     oElem
       Origin point.
   return value for CATScript applications, with (IDLRETVAL) function type

   **See also:** 
   
   **See also:** 

   **Parameters:**

     iI
       Axis system index (1 for profile plane, 2 for first sweep plane).
 
     oElem
       Inversion value:
 ** Inversion values : **
   
   =  1 - CATGSMAxisInversionMode_None : no axis inverted.
   
   =  2 - CATGSMAxisInversionMode_X : only X axis inverted.
   
   =  3 - CATGSMAxisInversionMode_Y : only Y axis inverted.
   
   =  4 - CATGSMAxisInversionMode_Both : both axes inverted.

   **See also:** 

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

     iI
       Angle value index (1: start value, 2: end value).
 
     iElem
       Angle value.

   **See also:** 

   **Deprecated:** 
    V5R16 CATHybridShapeSweepExplicit#SetRelimiters
  Sets the elements relimiting the spine (or the default spine).
   
 param :  ipIAElem1 
   First relimiting feature (plane or point)
   
 param :  ipIAElem2
   Second relimiting feature (plane or point)

   **Parameters:**

     iI
       Index of numerical positioning coordinates in profile
           (value 1) or first sweep plane (value 2) axis system.
 
     iElem
       Angle value.

   **See also:** 

   **Parameters:**

     iI
       Index of numerical positioning coordinates in profile
           (value 1 or 2) or first sweep plane (value 3 or 4) axis system.
 
     iElem
       Coordinate value.

   **See also:** 

   **Parameters:**

     iI
       Plane index : 1 for profile plane, 2 for first sweep plane.
 
     iElem
       Direction element.

   **See also:** 
   
   **See also:** 

   **Parameters:**

     iI
       Plane index : 1 for profile plane, 2 for first sweep plane.
 
     iElem
       Origin point.

   **See also:** 
   
   **See also:** 

   **Parameters:**

     iI
       Axis system index (1 for profile plane, 2 for first sweep plane).
 
     iElem
       Inversion value:  

 ** Inversion values : **
   
   =  1 - CATGSMAxisInversionMode_None : no axis inverted.
   
   =  2 - CATGSMAxisInversionMode_X : only X axis inverted.
   
   =  3 - CATGSMAxisInversionMode_Y : only Y axis inverted.
   
   =  4 - CATGSMAxisInversionMode_Both : both axes inverted.

   **See also:** 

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
